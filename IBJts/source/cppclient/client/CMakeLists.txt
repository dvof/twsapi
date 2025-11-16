file(GLOB SOURCES
    "*.cpp"
    "protobufUnix/*.pb.cc"
)
file(GLOB HEADERS "*.h")
set(twsapi_VERSION 9.79.02)
find_package(Protobuf REQUIRED)
add_library(twsapi SHARED ${SOURCES})

target_include_directories(twsapi PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/protobufUnix
)

target_link_libraries(twsapi
    PUBLIC
        protobuf::libprotobuf
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/libbid.so
)

# On Windows (including MinGW), link against Winsock 2
if( WIN32 )
    target_link_libraries( twsapi
        PUBLIC
        ws2_32
    )
endif()
if( MSVC )
    target_compile_options( twsapi PRIVATE /W3 )
else()
    target_compile_options( twsapi PRIVATE -Wall -Wextra -pedantic -Wno-unused-parameter )
endif()
set_target_properties(twsapi
    PROPERTIES
    PREFIX "lib"
    DEBUG_POSTFIX "d"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
    PUBLIC_HEADER "${HEADERS}"
)
install(TARGETS twsapi EXPORT twsapi-targets PUBLIC_HEADER DESTINATION include/twsapi LIBRARY DESTINATION lib)
