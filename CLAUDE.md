# 项目规则 — VSCODE_TEXT (STM32F103 嵌入式开发)

## 项目概述
- 芯片：STM32F103xB
- 框架：STM32CubeMX + HAL 库
- 构建系统：CMake
- 编译器：ARM GCC (arm-none-eabi-gcc)

## 关键规则

### 1. CMake 修改规则
- **只允许修改根目录的 `CMakeLists.txt`**（即项目根路径下的那个）
- **严禁修改** `cmake/stm32cubemx/CMakeLists.txt`，该文件由 STM32CubeMX 自动生成，手动修改会在下次 CubeMX 重新生成时丢失
- 所有用户自定义的源文件、头文件路径、编译宏、链接库等，都添加到根 `CMakeLists.txt` 中对应的 `# Add user ...` 注释区域

### 2. 源代码修改规则（USER CODE 区域）
- **所有用户代码必须写在 `/* USER CODE BEGIN X */` 和 `/* USER CODE END X */` 注释对之间**
- **严禁在 USER CODE 注释对之外写入任何代码**，否则会在 CubeMX 重新生成代码时被覆盖丢失
- 常见的 USER CODE 区域包括：
  - `USER CODE BEGIN Includes` / `USER CODE END Includes` — 用户头文件包含
  - `USER CODE BEGIN PV` / `USER CODE END PV` — 用户私有变量
  - `USER CODE BEGIN PFP` / `USER CODE END PFP` — 用户私有函数原型
  - `USER CODE BEGIN 0` / `USER CODE END 0` — 用户私有代码（main 函数外）
  - `USER CODE BEGIN 1` / `USER CODE END 1` — main 函数内最开头
  - `USER CODE BEGIN 2` / `USER CODE END 2` — 外设初始化之后
  - `USER CODE BEGIN 3` / `USER CODE END 3` — while(1) 循环体内
  - `USER CODE BEGIN 4` / `USER CODE END 4` — 用户函数定义区域
  - `USER CODE BEGIN WHILE` / `USER CODE END WHILE` — while(1) 循环开头

### 3. CubeMX 生成文件清单
以下文件由 STM32CubeMX 生成，修改时务必遵守规则 2（只写在 USER CODE 区域内）：
- `Core/Src/main.c`
- `Core/Src/stm32f1xx_it.c`
- `Core/Src/stm32f1xx_hal_msp.c`
- `Core/Inc/main.h`
- `Core/Inc/stm32f1xx_it.h`
- `Core/Inc/stm32f1xx_hal_conf.h`

### 4. 项目目录结构
```
VSCODE_TEXT/
├── CMakeLists.txt          ← 唯一允许修改的 CMake 文件
├── cmake/
│   └── stm32cubemx/
│       └── CMakeLists.txt  ← CubeMX 生成，禁止修改
├── Core/
│   ├── Inc/                ← 头文件
│   └── Src/                ← 源文件（遵守 USER CODE 规则）
├── Drivers/                ← HAL 库 + CMSIS（通常不修改）
└── startup_stm32f103xb.s   ← 启动文件
```
