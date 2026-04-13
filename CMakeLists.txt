cmake_minimum_required(VERSION 3.30)
project(My_C_header)

set(CMAKE_CXX_STANDARD 20)



add_library(My_C_header
		My_C_header.c
)

target_include_directories(My_C_header PUBLIC ${CMAKE_CURRENT_LIST_DIR}/My_C_header
    #Own_headers
 #"C:\\Users\\tuuli\\CLionProjects\\Own_headers"
        #"C:/Users/tuuli/CLionProjects/Own_headers"
	    #"C:/Users/tuuli/CLionProjects/My_C_header"
)

target_link_libraries(My_C_header)