# make SRC="Examples/LCD/lcd_example1.c OUT=a1"
# make clean SRC=lcd_example1.c


# Change these to match your board
MCU        ?= atmega32
F_CPU      ?= 8000000UL

# SRC: path to the program that has main()
# OUT: output name (defaults to the source file name)
SRC        ?=
OUT        ?= $(shell basename "$(SRC)" .c)

# Output mirrors the source folder, so same-named programs don't collide
BUILD := build
DIR    = $(BUILD)/$(shell dirname "$(SRC)")
ELF    = $(DIR)/$(OUT).elf
HEX    = $(DIR)/$(OUT).hex

CFLAGS  := -mmcu=$(MCU) -DF_CPU=$(F_CPU) -Os -std=gnu99 -Wall -Wextra \
           -ffunction-sections -fdata-sections -ImyUtils
LDFLAGS := -Wl,--gc-sections

.PHONY: all new clean

# Always rebuilds. find handles folder names that contain spaces.
all:
	@mkdir -p "$(DIR)"
	@test -f "$(SRC)" || { echo 'Usage: make SRC="path/to/file.c" [OUT=name]'; exit 1; }
	find "$(SRC)" myUtils -name "*.c" -exec avr-gcc $(CFLAGS) $(LDFLAGS) -o "$(ELF)" {} +
	avr-objcopy -O ihex -R .eeprom "$(ELF)" "$(HEX)"
	avr-size "$(ELF)"

# Creates SRC with a starter main, but never overwrites an existing file
new:
	@test -n "$(SRC)" || { echo 'Usage: make new SRC=name.c'; exit 1; }
	@test ! -e "$(SRC)" || { echo "$(SRC) already exists"; exit 1; }
	@printf '%s\n' \
	  '#include "HAL/LCD/LCD_interface.h"' \
	  '' \
	  'int main(void)' \
	  '{' \
	  '    LCD_vInit();' \
	  '    LCD_vSend_String((uint8_t *)"Hello");' \
	  '' \
	  '    while (1)' \
	  '    {' \
	  '    }' \
	  '}' > "$(SRC)"
	@echo "Created $(SRC)"

# Removes only the files of the program you name
clean:
	@test -n "$(SRC)" || { echo 'Usage: make clean SRC="path/to/file.c" [OUT=name]'; exit 1; }
	rm -f "$(ELF)" "$(HEX)"