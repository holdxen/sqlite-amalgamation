cmake_minimum_required(VERSION 3.15)
project(sqlite3 C)

add_library(sqlite3 SHARED sqlite3.c)

target_include_directories(sqlite3 PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

if(WIN32)
    target_compile_definitions(sqlite3 PRIVATE "SQLITE_API=__declspec(dllexport)")
    target_compile_options(sqlite3 PRIVATE /MD)
    target_link_libraries(sqlite3 PRIVATE ws2_32)
else()
    set_target_properties(sqlite3 PROPERTIES
        POSITION_INDEPENDENT_CODE ON
    )
    if(APPLE)
        set_target_properties(sqlite3 PROPERTIES
            INSTALL_NAME_DIR "@rpath"
        )
    endif()
endif()

if(UNIX AND NOT APPLE)
    target_link_libraries(sqlite3 PRIVATE pthread dl m)
elseif(APPLE)
    target_link_libraries(sqlite3 PRIVATE pthread dl m)
endif()

# Install library
install(TARGETS sqlite3
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
)

# Install headers
install(FILES sqlite3.h sqlite3ext.h DESTINATION include)

# Generate and install pkg-config file
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/sqlite3.pc"
"prefix=${CMAKE_INSTALL_PREFIX}
exec_prefix=\${prefix}
libdir=\${exec_prefix}/lib
includedir=\${prefix}/include

Name: sqlite3
Description: SQLite database engine
Version: 3.53.2
Libs: -L\${libdir} -lsqlite3
Libs.private: -lpthread -ldl -lm
Cflags: -I\${includedir}
")

install(FILES "${CMAKE_CURRENT_BINARY_DIR}/sqlite3.pc"
    DESTINATION lib/pkgconfig
)
