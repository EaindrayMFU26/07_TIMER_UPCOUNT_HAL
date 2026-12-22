# Timer up-counting with HAL, and two LED projects

Three STM32CubeIDE projects from the same lab session, one per folder.

| Folder | What it does | MCU and clock |
|---|---|---|
| [`counter/`](counter) | Starts TIM9 counting up with its update interrupt enabled | STM32F429ZI, 180 MHz |
| [`led_project/`](led_project) | Blinks an LED on PE8 once a second | STM32F429ZI, 168 MHz |
| [`led_project2/`](led_project2) | Configures PE8 as an output by hand with `HAL_GPIO_Init()` | STM32F429ZI, 180 MHz |

All three use the CubeMX board STM32F429I-DISC1, CubeMX 6.14 and STM32Cube FW_F4 1.28.2.

## counter

- TIM9 runs from the 180 MHz APB2 timer clock with prescaler 167 and period 9999, so it overflows about
  107 times a second. (The prescaler of 167 gives exactly 1 MHz ticks, and 100 overflows a second, on a
  168 MHz clock.)
- `main()` calls `HAL_TIM_Base_Start_IT(&htim9)`. There is no `HAL_TIM_PeriodElapsedCallback()` yet, so the
  interrupt fires but does nothing visible. PD12 to PD15 are set up as outputs but not used yet.

## led_project

The STM32F429I-DISC1 board template with a main loop that toggles PE8 and waits 1000 ms. The same project is
in its own repository, [Led_Project_1_2](https://github.com/EaindrayMFU26/Led_Project_1_2).

## led_project2

An earlier version of [Led_project_2](https://github.com/EaindrayMFU26/Led_project_2): it fills a
`GPIO_InitTypeDef` for PE8 and calls `HAL_GPIO_Init()`, without the interrupt that toggles the LED.

## Run them

In STM32CubeIDE: File › Import › Existing Projects into Workspace, select this folder, and tick the projects to
import. Each one builds and flashes on its own.
