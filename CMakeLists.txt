cmake_minimum_required(VERSION 3.10)
# Allow the user to specify the MSVC runtime
if (POLICY CMP0091) # >= 3.15
  cmake_policy(SET CMP0091 NEW)
endif()
set(MYFRAME_VERSION "1.1.2" CACHE STRING "myframe project version")
project(myframe
  VERSION ${MYFRAME_VERSION}
  LANGUAGES CXX
)

### options
option(MYFRAME_USE_CV "Using conditional variables for thread communication" ON)
option(MYFRAME_GENERATE_EXAMPLE "Generate example library" ON)
option(MYFRAME_GENERATE_TEST "Generate test executable program" ON)
option(MYFRAME_INSTALL_LAUNCHER "Install launcher program" ON)
option(MYFRAME_ENABLE_ASAN "Enable ASAN" OFF)
option(MYFRAME_ENABLE_PYBIND "Enable Python bindings" OFF)

### cmake module
set(CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")

### compile/link options
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_C_VISIBILITY_PRESET hidden)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

add_compile_options(
  # MSVC
  $<$<CXX_COMPILER_ID:MSVC>:/source-charset:utf-8>
  $<$<CXX_COMPILER_ID:MSVC>:/wd4251>
  # GNU,Clang,AppleClang
  $<$<CXX_COMPILER_ID:GNU>:-Werror> # 将警告视为错误
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wall> # 开启常用警告
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wextra> # 比-Wall更严格的警告
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wfloat-equal> # 浮点数比较警告
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wnon-virtual-dtor> # 警告具有虚函数的类没有虚析构函数
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Woverloaded-virtual> # 警告派生类函数隐藏基类中的虚函数重载
  $<$<CXX_COMPILER_ID:GNU>:-Wswitch-default> # 警告 switch 语句中缺少 default 标签
  $<$<CXX_COMPILER_ID:GNU>:-Wsign-promo> # 警告隐式类型转换可能会改变符号
  $<$<CXX_COMPILER_ID:GNU>:-Wextra-semi> # 警告多余的分号
)
if (NOT MYFRAME_ENABLE_PYBIND)
  # 添加该编译选项会导致swig代码编译失败
  add_compile_options(
    $<$<CXX_COMPILER_ID:GNU>:-pedantic-errors> # 要求编译器严格遵守 ISO C++ 标准，对使用标准不允许的扩展进行错误处理。
    $<$<CXX_COMPILER_ID:GNU>:-Wsuggest-override> # 建议派生类重写虚函数时显式使用 override
    $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wshadow> # 警告变量名称遮蔽外层作用域的变量
    $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wcast-qual> # 警告通过类型转换移除对象的 const 或 volatile 限定符
    $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wold-style-cast> # 警告使用 C 风格类型转换
  )
endif()
if (MYFRAME_ENABLE_ASAN)
  add_compile_options(
    $<$<AND:$<CXX_COMPILER_ID:GNU,Clang,AppleClang>,$<CONFIG:Debug>>:-fsanitize=address,undefined>
    $<$<AND:$<CXX_COMPILER_ID:GNU,Clang,AppleClang>,$<CONFIG:Debug>>:-fno-omit-frame-pointer>
  )
  add_link_options(
    $<$<AND:$<CXX_COMPILER_ID:GNU,Clang,AppleClang>,$<CONFIG:Debug>>:-fsanitize=address,undefined>
    $<$<AND:$<CXX_COMPILER_ID:GNU,Clang,AppleClang>,$<CONFIG:Debug>>:-fno-omit-frame-pointer>
  )
endif ()

### install path
message(STATUS "Install prefix ${CMAKE_INSTALL_PREFIX}")
set(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_PREFIX}/lib")
set(MYFRAME_BIN_DIR "bin")
set(MYFRAME_INC_DIR "include")
set(MYFRAME_LIB_DIR "lib")
set(MYFRAME_LOG_DIR "log")
set(MYFRAME_SERVICE_DIR "service")
set(MYFRAME_CONF_DIR "conf")
set(MYFRAME_PYTHON_DIR "lib/python")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/output/${MYFRAME_BIN_DIR}")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/output/${MYFRAME_LIB_DIR}")
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/output/${MYFRAME_LIB_DIR}")

### deps libs
find_package(Threads REQUIRED)
find_package(jsoncpp REQUIRED)
find_package(glog REQUIRED)
if (MYFRAME_ENABLE_PYBIND)
  find_package(SWIG REQUIRED)
  find_package(Python COMPONENTS Development REQUIRED)
endif()

get_target_property(glog_lib_type glog::glog TYPE)
get_target_property(jsoncpp_lib_type JsonCpp::JsonCpp TYPE)

### sub directory
add_subdirectory(myframe)
if (MYFRAME_INSTALL_LAUNCHER)
  add_subdirectory(launcher)
endif()
if (MYFRAME_GENERATE_EXAMPLE)
  add_subdirectory(examples)
endif()
if (MYFRAME_GENERATE_TEST)
  enable_testing()
  add_subdirectory(tests)
endif()
if (MYFRAME_ENABLE_PYBIND)
  add_subdirectory(python)
endif()

### install file/dir
install(PROGRAMS
  "tools/myframe_setup.py"
  "tools/myframe_setup.sh"
  DESTINATION ${MYFRAME_BIN_DIR}
)
install(DIRECTORY DESTINATION ${MYFRAME_LOG_DIR})
install(DIRECTORY DESTINATION ${MYFRAME_SERVICE_DIR})
