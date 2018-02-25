OpenCL
November 1, 2017
Introduction
OpenCL components
OpenCL Memory hierarchy
OpenCL application development
Preparing OpenCL device data structures
Executing code on the device
Introduction
In today’s lab session we will learn about OpenCL. OpenCL (Open Computing Language) is the open, royalty-free standard for cross-platform, parallel programming that execute across heterogeneous platforms consisting of central processing units (CPUs), graphics processing units (GPUs), digital signal processors (DSPs), field-programmable gate arrays (FPGAs) and other processors or hardware accelerators. The OpenCL does not have its own separate language, instead OpenCL standard defines a set of data types, data structures, and functions that augment C/C++.

To facilitate portability between implementations for various host devices, programs in the OpenCL language are intended to be compiled at run-time.

For a quick summary of OpenCL components refer to OpenCL Reference Card.

OpenCL components
Before we start moving to coding using OpenCL, we need to understand the OpenCL Components and its architecture.

An implementation of the OpenCL standard consists of a library that implements the API for C/C++, and an OpenCL C compiler for the targeted devices:

C Host API: C API used to control the devices. (e.g., memory transfer, kernel compilation)
OpenCL C: Used on the device (kernel language)

OpenCL architecture mainly consists of

Host application: Host is a regular C/C++ application running on the user’s development system.
Kernel: Kernel is a specially coded function that is intended to be executed by one or more OpenCL-compliant devices. Kernels are sent to their intended device or devices by host applications.
Context: Context is a container for using host application and manages their connected devices.
Command Queue: Command queue is the mechanism through which the host tells devices what to do, and when a kernel is enqueued, the device will execute the corresponding function.
Program: Program is a collection of kernels and other functions. To create a kernel, the host selects a function from program and then it associates the kernel with argument data and dispatches it to command queue.
Devices: The collection of OpenCL devices to be used by the host, such as CPU, GPU, DSP, FPGA, etc.
Memory Objects: A set of memory objects visible to the host and the OpenCL devices. Memory objects contain values that can be operated on by instances of a kernel
Platforms: The host plus a collection of devices managed by the OpenCL framework that allow an application to share resources and execute kernels on devices in the platform. The Platform API discover the devices available to you.
For further detailed information on OpenCL Architecture and Models, check OpenCL Specification.

OpenCL Memory hierarchy
OpenCL defines a four-level memory hierarchy for the compute device:

Global: memory shared by all processing elements (__global)
Read-only: writable by the host CPU but not the compute devices (__constant)
local: shared by a group of processing elements (__local)
private: per-element private memory (e.g., registers; __private)
However, not every device needs to implement each level of this hierarchy in hardware. Consistency between the various levels in the hierarchy is relaxed in the OpenCL standard, and only enforced by explicit synchronization constructs.

OpenCL application development
As we outline the application development framework in OpenCL, inspect the vector addition code in today’s lab folder and identify relevant parts.

Preparing OpenCL device data structures
Host application
In developing an OpenCL project, the first step is to code the host application. This runs on a user’s computer (the host) and dispatches kernels to connected devices. The host application can be written in C/C++. Every host application requires five data structures: cl_device_id, cl_kernel,  cl_program, cl_command_queue, and cl_context. OpenCL is completely contained in a single header. The APIs are written in C, and there is a C++ wrapper. We will be using the C APIs for our lab.

OpenCL program starts with OpenCL header, exact path depends which OS you are using.

#ifdef __APPLE__
    #include "OpenCL/opencl.h"
#else
    #include "CL/cl.h"
#endif
Querying platforms and devices
Next, we need to find out which platforms are available

cl_int clGetPlatformIDs(cl_uint num_entries,
                        cl_platform_id *platforms,
                        cl_uint *num_platforms)
num_entries is the number of cl_platform_id entries that can be added to platforms. If  platforms is not NULL, the num_entries must be greater than zero. Upon return, platforms is a list of OpenCL platforms found and num_platforms is the number of OpenCL platforms available. If either platforms or num_platforms argument is NULL, that argument is ignored.

Now, we can obtain a list of devices available on a platform

cl_int clGetDeviceIDs(cl_platform_id platform,
                      cl_device_type device_type,
                      cl_uint num_entries,
                      cl_device_id *devices,
                      cl_uint *num_devices)
platform refers to the platform ID returned by clGetPlatformIDs. device_type is a bitfield that identifies the type of OpenCL device such as CL_DEVICE_TYPE_CPU, CL_DEVICE_TYPE_GPU,  CL_DEVICE_TYPE_ALL, etc. num_entries is the number of cl_device_id entries that can be added to devices. devices is returned as a list of OpenCL devices found and num_devices is the number of OpenCL devices available that match device_type. If either of devices or num_devices is NULL, that argument is ignored.

For example, one can query one GPU by

clGetPlatformIDs(1, &platform, NULL);
clGetDeviceIDs(platform, CL_DEVICE_TYPE_GPU, 1, &device, NULL);
Creating OpenCL context
Next, the application creates a context containing device list—i.e., the device structure queried earlier. Contexts are used by the OpenCL runtime for managing objects such as command-queues, memory, program and kernel objects and for executing kernels on one or more devices specified in the context.

//typedef void (CL_CALLBACK *cl_callback_t)(const char *errinfo, const void *private_info, size_t cb, void *user_data),
cl_context clCreateContext(const cl_context_properties *properties,
                           cl_uint num_devices,
                           const cl_device_id *devices,
                           cl_callback_t pfn_notify,
                           void *user_data,
                           cl_int *errcode_ret)
Important arguments in declaration above are num_devices that tells about number of devices in  devices list and the devices which is the list of device IDs. Devices in same shared context can share the data.

Creating command queue
After creating context with the devices, we need to create command queue to allow us to talk to the device or devices. We need to have at least single command queue for devices in the system. To create command queue, we call clCreateCommandQueue

cl_command_queue clCreateCommandQueue(cl_context context,
                                      cl_device_id device,
                                      const cl_command_queue_properties properties,
                                      cl_int *errcode_ret)
device must be a device associated with the context created before. properties is a bitfield and specifies a list of properties for the command queue, such as  CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE, CL_QUEUE_PROFILING_ENABLE or 0.

For example,

queue_dev1 = clCreateCommandQueue(context, devices[0], 0, &err);
queue_dev2 = clCreateCommandQueue(context, devices[1], 0, &err);
Creating and building program object
Next in application, we create a program object from the source code in the kernel file, typically named with a .cl extension. Specifically, the code reads the file’s content into a char array called  program_buffer, and then calls clCreateProgramWithSource

cl_program clCreateProgramWithSource(cl_context context,
                                     cl_uint count,
                                     const char **strings,
                                     const size_t *lengths,
                                     cl_int *errcode_ret)
strings is an array of count pointers to optionally null-terminated character strings that make up the source code. lengths argument is an array with the number of chars in each string (i.e, the string length).

Once the program is created, its source code must be compiled for the devices in the context. The function that accomplishes this is clBuildProgram

//typedef void (CL_CALLBACK *cl_callback_t)(cl_program program, void *user_data)
cl_int clBuildProgram(cl_program program,
                      cl_uint num_devices,
                      const cl_device_id *device_list,
                      const char *options,
                      cl_callback_t pfn_notify,
                      void *user_data)
device_list is a pointer to a list of devices associated with the program. If device_list is NULL, the program executable is built for all devices associated with the program for which a source or binary has been loaded. pfn_notify is a function pointer to a notification routine. The notification routine is a callback function that an application can register and which will be called when the program executable has been built (successfully or unsuccessfully). options is a string of characters of OpenCL specific options for building the program.

Creating kernel object
A kernel is a function declared in a program. A kernel is identified by the __kernel qualifier in a program. kernels are written in the OpenCL C which is a subset of C and provides a rich set of built-in functions for scalar and vector operations.

After a cl_program has been compiled, kernels can be created from its functions:

cl_kernel clCreateKernel(cl_program program,
                         const char *kernel_name,
                         cl_int *errcode_ret)
program is a program object with a successfully built executable. kernel_name is a function name in the program declared with the __kernel qualifier. Similarly, the function  clCreateKernelsInProgram creates kernel objects for all kernel functions in program.

To execute a kernel on an OpenCL device, the kernel arguments must be set. The function  clSetKernelArg is used to set the argument value for a specific argument of a kernel

cl_int clSetKernelArg(cl_kernel kernel,
                      cl_uint arg_index,
                      size_t arg_size,
                      const void *arg_value)
arg_index is the argument index.

Creating memory buffer
A buffer object stores a one-dimensional collection of elements. Elements of a buffer object can be a scalar data type (such as an int, float), vector data type, or a user-defined structure. Since a device can have different memory space, we need to move data from host to device and back. GPUs for instance have on-board memory which is completely separate from the host memory.

cl_mem clCreateBuffer(cl_context context,
                      cl_mem_flags flags,
                      size_t size,
                      void *host_ptr,
                      cl_int *errcode_ret)
size is the size in bytes of the buffer memory object to be allocated. host_ptr is a pointer to the buffer data in the host address space that may already be allocated by the application. flags is a bit-field that to specify allocation and usage information for the buffer object, such as `CL_MEM_READ_WRITE, CL_MEM_READ_ONLY, CL_MEM_WRITE_ONLY, CL_MEM_HOST_WRITE_ONLY, etc. If flag is 0, then default (CL_MEM_READ_WRITE) is used.

Reading, writing, and copying buffer objects
The following function is used to read from a buffer object to host memory

cl_int clEnqueueReadBuffer(cl_command_queue command_queue,
                           cl_mem buffer,
                           cl_bool blocking_read,
                           size_t offset,
                           size_t size,
                           void *ptr,
                           cl_uint num_events_in_wait_list,
                           const cl_event *event_wait_list,
                           cl_event *event)
command_queue refers to the queue in which the read/write command will be queued. buffer refers to a valid buffer object. blocking_read and blocking_write indicate if the read and write operations are blocking or non-blocking. If blocking_read is CL_FALSE, then the read command is non-blocking and clEnqueueReadBuffer queues a non-blocking read command and returns. The event argument returns an event object which can be used to query the execution status of the read command. When the read command has completed, the contents of the buffer that ptr points to can be used by the application. blocking_write flag follows the same pattern. offset is the offset in bytes in the buffer object to read from or write to. size is the size in bytes of data being read or written.

clEnqueueWriteBuffer has similar signature and is used to write to a buffer object from host memory.

Executing code on the device
At this point, the application has created all the runtime data structures (device, kernel, program, command queue, and context) needed by an OpenCL host application. Now, it can deploys the kernel to devices.

Executing Kernel Objects
Parallel work is submitted to devices by launching kernels. To deploy the kernel to a device one uses  clEnqueueNDRangeKernel. Not only does this function deploy kernels to devices, it also identifies how many work-items should be generated to execute the kernel (global_size) and the number of work-items in each work-group (local_size).

The OpenCL programming model is SPMD (single program, multiple data). The fine-grained object that runs a code on the device is called a work item. Each work item has a unique index. A monolithic array of work items is typically divided into work groups. Within a work group, work items cooperate via shared memory, atomic operations and barrier synchronization. However, work items in different work groups cannot cooperate.

cl_int clEnqueueNDRangeKernel(cl_command_queue command_queue,
                              cl_kernel kernel,
                              cl_uint work_dim,
                              const size_t *global_work_offset,
                              const size_t *global_work_size,
                              const size_t *local_work_size,
                              cl_uint num_events_in_wait_list,
                              const cl_event *event_wait_list,
                              cl_event *event)
For example, to execute a kernel by eight work-items divided into two work-groups of four work-items each, one writes

global_size = 8;
local_size = 4;
clEnqueueNDRangeKernel(queue, kernel, 1, NULL, &global_size,
                       &local_size, 0, NULL, NULL);
In clEnqueueNDRangeKernel, work_dim is the number of dimensions used to specify the global work-items. global_work_offset, global_work_size, and local_work_size are all arrays of size  work_dim. global_work_offset describes the offset used to calculate the global ID of a work-item.  global_work_size describes the number of global work-items in each work_dim dimensions that will execute the kernel function. local_work_size is an array describing the number of work-items that make up a work-group (also referred to as the size of the work-group) that will execute the kernel specified by kernel. If local_work_size is NULL, then the OpenCL implementation will determine how to be break the global work-items into appropriate work-group instances.

Built-in functions
There are few built-in work-item functions that can be used to query the number of dimensions, the global and local work sizes specified to clEnqueueNDRangeKernel, and the global and local identifiers of each work-item when this kernel is being executed on a device.

During execution, using these functions, a work item can decide which piece of data to operate on.

uint get_work_dim() returns the number of dimensions in use. This is the value given to the work_dim argument specified in clEnqueueNDRangeKernel.
size_t get_global_size(uint dimindx) returns the number of global work-items specified for dimension identified by dimindx. This value is given by the  global_work_size argument to clEnqueueNDRangeKernel. Valid values of dimindx are 0 to get_work_dim()–1.
size_t get_global_id(uint dimindx) returns the unique global work-item ID value for dimension identified by dimindx.
size_t get_local_size(uint dimindx) returns the number of local work-items specified for dimension identified by dimindx. This value is given by the  local_work_size argument to clEnqueueNDRangeKernel.
size_t get_local_id(uint dimindx) returns the unique local work-item ID value for dimension identified by dimindx.
size_t get_group_id(uint dimindx): returns the work-group ID.
Address spaces
The address space qualifier may be used in variable declarations to specify the region of memory that is used to allocate the object. The C syntax for type qualifiers is extended in OpenCL to include an address space name as a valid type qualifier. If the type of an object is qualified by an address space name, the object is allocated in the specified address name; otherwise, the object is allocated in the generic address space (__private). There is no address space for function return values. Using an address space qualifier in a function return type declaration will generate a compilation error.

OpenCL implements the following disjoint address spaces:

__global is used to refer to memory objects (buffer or image objects) allocated from the global memory pool.
__local is used to describe variables that need to be allocated in local memory and are shared by all work-items of a work-group.
__constant is used to describe variables allocated in global memory and which are accessed inside kernels as read-only variables. These read-only variables can be accessed by all (global) work-items of the kernel during its execution.
__private is the default qualifier for variables inside a kernel function not declared with an explicit address space qualifier, all variables inside non-kernel functions, and all function arguments are in private address space.
Tasks

Describe whether and how the OpenCL kernel iterates over items in the input vectors when executing vector_add.
Mandelbrot set is defined as the set of complex numbers c for which the quadratic map

zn+1=z2n+c,z0=0,(1)

is bounded. Complex number z=x+iy could be identified with a point in ℝ2 as p=(x,y). Our objective is to write a program that generates the bitmap of the Mandelbrot set.

To decide whether a pixel is inside the set, you can apply Eq. (1), for some number of iterations m and stop if |zk|>2 for any k≤m.

Write an OpenCL function that generates the Mandelbrot set. This function needs to take care of all the required setup for OpenCL.

void(real_t xmin, real_t xmax, real_t ymin, real_t ymax, int n,
     int max_iter, int *mandelbrot);
The input domain is rectangle defined by [xmin,xmax]×[ymin,ymax].
There are n pixels in the x direction and n pixels in the y direction.
The output mandelbrot is an array of size n2 corresponding to each pixel. It holds the number if iteration it takes the series to diverge or  max_iter. Points with max_iter are assumed to be inside the set.

Experiment with the local_size argument to  clEnqueueNDRangeKernel and report any effect you observe.
Report timing for n=256,512,1024,2048.

Credits: 60 points (bonus).
Due: Wednesday, November 29, 3pm.