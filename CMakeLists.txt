cmake_minimum_required(VERSION 4.2)
project(LVBMS C)

set(CMAKE_C_STANDARD 11)

add_executable(LVBMS
        Driver/fsm.c
        App/main.c
        App/interface.c
        Driver/adbms.c
        Driver/Protocols/can.c
        Driver/Protocols/i2c.c
        Driver/Protocols/spi.c)
