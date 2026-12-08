#include "halo.h"

/* Send formatted output to the firmware log. */
#define printf sim_printf
extern int sim_printf(const char* fmt, ...);

void fw_main(void)
{
    int number = 42;
    double decimal = 3.14;

    printf("<t:i> <m:fw> Hello world!\n");
    printf("<t:i> <m:fw> Integer: %d\n", number);
    printf("<t:i> <m:fw> Floating point: %.2f\n", decimal);

    /* Configure ENABLE, DIR and STEP as outputs; HOME and END as inputs. */
    WRITE_REGISTER(0x40000000, 0x07);
    /* Enable the driver with DIR and STEP low. */
    WRITE_REGISTER(0x40000008, 0x01);
    delay_us(20);

    /* Read the GPIO pin states. */
    unsigned int gpio_input = READ_REGISTER(0x40000004);
    printf("<t:i> <m:fw> GPIO input: 0x%x\n", gpio_input);

    /* Bit 4 indicates that the END limit is active. */
    if (gpio_input & 0x10)
    {
        printf("<t:i> <m:fw> Cannot step up: END limit is active\n");
        return;
    }

    /* Select up and keep STEP low. */
    WRITE_REGISTER(0x40000008, 0x03);
    delay_us(20);
    /* Raise STEP to request one upward step. */
    WRITE_REGISTER(0x40000008, 0x07);
    delay_us(20);
    /* Lower STEP to complete the pulse. */
    WRITE_REGISTER(0x40000008, 0x03);
    delay_us(200);
    printf("<t:i> <m:fw> Requested one step up\n");

    /* Read the GPIO pin states after moving up. */
    gpio_input = READ_REGISTER(0x40000004);
    printf("<t:i> <m:fw> GPIO input after stepping up: 0x%x\n", gpio_input);
    /* Bit 3 indicates that the HOME limit is active. */
    if (gpio_input & 0x08)
    {
        printf("<t:i> <m:fw> Cannot step down: HOME limit is active\n");
        return;
    }

    /* Select down and keep STEP low. */
    WRITE_REGISTER(0x40000008, 0x01);
    delay_us(20);
    /* Raise STEP to request one downward step. */
    WRITE_REGISTER(0x40000008, 0x05);
    delay_us(20);
    /* Lower STEP to complete the pulse. */
    WRITE_REGISTER(0x40000008, 0x01);
    delay_us(200);
    printf("<t:i> <m:fw> Requested one step down\n");
}