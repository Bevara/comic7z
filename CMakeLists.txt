cmake_minimum_required(VERSION 3.7)
project(Filters)

include(filters.cmake)

add_definitions(-fpic -fvisibility=hidden)

SET(COMIC7Z_SRC
        ${CMAKE_CURRENT_SOURCE_DIR}/dmx_comic.c
        ${CMAKE_CURRENT_SOURCE_DIR}/cb_archive.c
        ${CMAKE_CURRENT_SOURCE_DIR}/comic_page.c
        ${CMAKE_CURRENT_SOURCE_DIR}/arc_stubs.c
)

# liblzma, zlib and bzip2 (the last two are emscripten's ports) are the
# compressions of 7z.
SET(COMIC7Z_LIBS
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/libarchive.a
        ${CMAKE_CURRENT_SOURCE_DIR}/lib/liblzma.a
)

SET(COMIC7Z_INC
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_CURRENT_SOURCE_DIR}/include
        ${CMAKE_CURRENT_SOURCE_DIR}/include/libarchive
)

add_filter(comic7z
        "${COMIC7Z_SRC}"
        "${COMIC7Z_LIBS}"
        []
        ""
        "${COMIC7Z_INC}"
        "-s USE_ZLIB=1 -s USE_BZIP2=1 -lz -lbz2"
        "1")
