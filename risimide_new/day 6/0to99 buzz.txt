#include "halo.h"

#define printf sim_printf
extern int sim_printf(const char *fmt, ...);

/* 7-Segment Display */
#define SEG_DIR     0x40000000
#define SEG_OUT     0x40000008

/* PWM 0 Registers */
#define PWM_PERIOD  0x40004000
#define PWM_DUTY    0x40004004
#define PWM_CTRL    0x40004008

/* Buzzer pitch limits */
#define ARR_HIGH_PITCH  11362
#define ARR_LOW_PITCH   30325

#define ARR_REST        0

/* Initialize PWM */
static void pwm_init(void)
{
    WRITE_REGISTER(PWM_CTRL, 0x00);
    WRITE_REGISTER(PWM_PERIOD, ARR_LOW_PITCH);
    WRITE_REGISTER(PWM_DUTY, 0);
}

/* Initialize display */
static void display_init(void)
{
    WRITE_REGISTER(SEG_DIR, 0xFF);
    WRITE_REGISTER(SEG_OUT, 0x00);
}

/* Set buzzer pitch */
static void set_tune(unsigned int arr)
{
    WRITE_REGISTER(PWM_PERIOD, arr);
    WRITE_REGISTER(PWM_DUTY, arr / 2);
}

/* Turn buzzer off */
static void buzzer_off(void)
{
    WRITE_REGISTER(PWM_DUTY, ARR_REST);
}

int fw_main(void)
{
    int num;
    unsigned int arr;

    display_init();
    pwm_init();

    delay_us(100);

    /* Count from 1 to 99 */
    for (num = 1; num <= 99; num++)
    {
        int tens = num / 10;
        int units = num % 10;

        /* Display number */
        WRITE_REGISTER(SEG_OUT, (units << 4) | tens);

        /* Calculate increasing pitch */
        arr = ARR_LOW_PITCH -
              ((ARR_LOW_PITCH - ARR_HIGH_PITCH) * (num - 1)) / 98;

        /* Play one beep */
        set_tune(arr);
        delay_us(100);

        /* Create gap between beeps */
        buzzer_off();
        delay_us(100);
    }

    /* Stop buzzer */
    buzzer_off();

    /* Keep 99 displayed */
    while (1)
    {
        delay_us(100);
    }

    return 0;
}
