# 无忧AI综合插件 (vu.dll)

无忧AI综合插件是一个功能强大的开发工具库，提供多种实用功能，包括自动化操作、图像识别、内存读写、AI算法等，为开发者提供全面的技术支持。

官方网址：http://www.voouer.com/

QQ群:659388326

## ✨ 核心功能

### 📊 基本设置
- **实例创建**：通过`Create()`方法创建库实例，`CreateRemote()`用于远程创建
- **版本管理**：通过`Ver()`方法获取当前组件版本号
- **路径设置**：通过`SetPath()`和`GetPath()`方法管理资源文件路径
- **加密解密**：通过`Crypt()`方法进行数据加密解密操作

### 🤖 AI功能
- **AI找图**：智能图像识别和匹配功能
- **OCR文字识别**：
  - **基础OCR**：`string Ocr(x1, y1, x2, y2, color_format, sim)` - 识别指定区域文字
    - 参数：
      - `x1, y1, x2, y2`：识别区域坐标
      - `color_format`：颜色格式字符串
      - `sim`：相似度（0.1-1.0）
    - 返回值：识别到的字符串
    - 示例：`string text = vu.Ocr(0, 0, 100, 50, "RGB", 0.8);`
    
  - **AI OCR**：`AiOcrSetModel()`等方法实现高级文字识别功能

- **YOLO目标检测**：基于YOLO算法的物体识别功能,支持v5-v11版本
- **LLM语言模型**：大语言模型相关功能
- **声音处理**：音频相关的AI处理功能

### 🧠 内存操作
- **内存读写**：
  - `long ReadInt(hwnd, addr, type)` - 读取指定内存地址的整数值
    - 参数：
      - `hwnd`：窗口句柄
      - `addr`：内存地址字符串
      - `type`：数据类型（8/16/32/64）
    - 返回值：读取到的整数值
    - 示例：`long value = vu.ReadInt(hwnd, "0x400000", 32);`
  
  - `long WriteInt(hwnd, addr, type, v)` - 向指定内存地址写入整数值
    - 参数：
      - `hwnd`：窗口句柄
      - `addr`：内存地址字符串
      - `type`：数据类型（8/16/32/64）
      - `v`：要写入的整数值
    - 返回值：0失败，1成功

  - `string ReadData(hwnd, addr, type, len)` - 读取指定长度的数据
  - `long WriteData(hwnd, addr, type, data)` - 写入数据到指定内存地址

- **内存查找**：`FindData()`, `FindString()`, `FindInt()`等数据查找功能
- **Hook技术**：`HookCreate()`, `HookStart()`, `HookStop()`等钩子函数操作
- **进程注入**：`InjectFile()`等进程注入功能
- **数据转换**：`BytesToData()`, `DataToBytes()`等数据格式转换

### 🖥️ 后台设置与窗口操作
- **窗口查找**：`long FindWindow(title, class_name)` - 根据标题或类名查找窗口
  - 参数：
    - `title`：窗口标题字符串，支持部分匹配
    - `class_name`：窗口类名字符串，支持部分匹配
  - 返回值：窗口句柄，0表示未找到
  - 示例：`long hwnd = vu.FindWindow("窗口标题", "");`

- **窗口绑定**：`long BindWindowEx(hwnd, display, mouse, keypad, mode)` - 实现窗口绑定
  - 参数：
    - `hwnd`：窗口句柄
    - `display`：显示模式
    - `mouse`：鼠标模式
    - `keypad`：键盘模式
    - `mode`：其他模式设置
  - 返回值：0失败，1成功

- **窗口解绑**：`long UnBindWindow()` - 解除窗口绑定

- **输入控制**：`long LockInput(lock)` - 锁定或解锁输入设备
    - 参数：`lock` - 1锁定，0解锁
    - 返回值：0失败，1成功

### 🔍 图像识别与操作
- **图像查找**：`long FindPic(x1, y1, x2, y2, pic_path, delta_color, sim, dir, x, y)` - 在指定区域查找图像
  - 参数：
    - `x1, y1, x2, y2`：查找区域坐标
    - `pic_path`：图像文件路径，支持多图片|分隔
    - `delta_color`：颜色偏差值（如"203040"）
    - `sim`：相似度（0.1-1.0）
    - `dir`：查找方向（0-7）
    - `x, y`：输出参数，返回找到的图像坐标
  - 返回值：找到返回索引，未找到返回-1
  - 示例：
    ```c++
    long x, y;
    long ret = vu.FindPic(0, 0, 2000, 2000, "test.bmp", "000000", 1.0, 0, x, y);
    ```

- **颜色查找**：`long FindColor(x1, y1, x2, y2, color, sim, dir, x, y)` - 在指定区域查找颜色
  - 参数：
    - `x1, y1, x2, y2`：查找区域坐标
    - `color`：颜色值字符串
    - `sim`：相似度（0.1-1.0）
    - `dir`：查找方向（0-7）
    - `x, y`：输出参数，返回找到的颜色坐标
  - 返回值：0失败，1成功

### 🗺️ 导航功能
- **A*寻路算法**：`AStartSet()`, `AStartFindWay()`, `AStartNextWay()`等方法实现路径规划

### 📁 文件操作
- **文件读取**：`string ReadFile(file)` - 读取指定文件内容
  - 参数：
    - `file`：文件路径（绝对或相对路径）
  - 返回值：文件内容字符串
  - 示例：`string content = vu.ReadFile("test.txt");`

- **文件写入**：`long WriteFile(file, content)` - 向指定文件写入内容
  - 参数：
    - `file`：文件路径（绝对或相对路径）
    - `content`：要写入的字符串内容
  - 返回值：0失败，1成功
  - 示例：`long ret = vu.WriteFile("test.txt", "Hello World");`

- **文件复制**：`long CopyFile(source, destination)` - 复制文件
- **文件删除**：`long DeleteFile(file)` - 删除指定文件
- **文件夹创建**：`long CreateFolder(path)` - 创建文件夹

### ⌨️ 键鼠控制
- **鼠标移动**：`long MoveTo(x, y)` - 移动鼠标到指定坐标
  - 参数：`x, y` - 目标坐标
  - 返回值：0失败，1成功
  - 示例：`vu.MoveTo(100, 200);`

- **左键单击**：`long LeftClick()` - 鼠标左键单击
  - 返回值：0失败，1成功

- **右键单击**：`long RightClick()` - 鼠标右键单击
  - 返回值：0失败，1成功

- **按键操作**：`long KeyPress(vk_code)` - 按下并释放指定按键
  - 参数：`vk_code` - 虚拟键码
  - 返回值：0失败，1成功
  - 示例：`vu.KeyPress(0x41); // 按下A键`

### 📊 系统功能
- **命令执行**：`string ExecuteCmd(cmd, current_dir, time_out)` - 执行CMD命令
  - 参数：
    - `cmd`：要执行的CMD命令字符串
    - `current_dir`：执行命令时的当前目录
    - `time_out`：超时时间（毫秒），0表示一直等待
  - 返回值：命令执行结果，空字符串表示执行失败
  - 示例：`string res = vu.ExecuteCmd("dir", "", 0);`

- **时间获取**：`long GetTime()` - 获取当前系统时钟的毫秒数
  - 返回值：时间值（毫秒）
  - 示例：`long t1 = vu.GetTime();`

- **屏幕分辨率**：`long GetScreenWidth()`, `long GetScreenHeight()` - 获取屏幕分辨率
- **系统信息**：`string GetOS()` - 获取操作系统信息

## 🚀 快速开始

### 创建实例
```cpp
#include "your_header_file.h"

int main() {
    // 创建实例
    vusoft vu ;
    if (vu.Create() > 0) {
        std::cout << "实例创建成功" << std::endl;
        
        // 获取版本信息
        std::string version = vu.Ver();
        std::cout << "版本号：" << version << std::endl;
        
        // 设置资源路径
        vu.SetPath("D:\\Resource\\");
        
        // 使用完毕后销毁实例
        vu.Delete();
    } else {
        std::cout << "实例创建失败" << std::endl;
    }
    return 0;
}
```

### 图像查找示例
```cpp
// 图像查找
int intX = -1, intY = -1;
int ret = vu.FindPic(0, 0, 2000, 2000, "test.bmp|test2.bmp", "000000", 0.9, 0, intX, intY);
if (ret >= 0 && intX >= 0 && intY >= 0) {
    std::cout << "找到图像，索引：" << ret << ", 坐标：(" << intX << ", " << intY << ")" << std::endl;
} else {
    std::cout << "未找到图像" << std::endl;
}
```

### OCR文字识别示例
```cpp
// 基础OCR识别示例
string text = vu.Ocr(0, 0, 100, 50, "RGB", 0.8);
std::cout << "识别结果：" << text << std::endl;


// AI OCR识别示例
vu.SetPath("D:\OCR_Models\");
if (vu.AiOcrSetModel(0, "det_model.onnx", "rec_model.onnx", "rec_dict.txt") == 1) {
    std::cout << "OCR模型设置成功" << std::endl;
    
    // 进行AI OCR识别
    // 注意：实际AI OCR识别函数名可能不同，这里仅作示例
    // std::string result = vu.AiOcrDetectObjects(0, 0, 1000, 500);
    // std::cout << "识别结果：" << result << std::endl;
} else {
    std::cout << "OCR模型设置失败" << std::endl;
}
```



## 📖 文档

- **完整文档**：帮助手册.chm
- **函数参考**：函数.docx
- **模块说明**：各功能模块下的HTML文档

## 📋 使用要求

1. **系统要求**：Windows操作系统
2. **开发环境**：支持C++开发
3. **权限要求**：部分功能需要管理员权限
4. **硬件要求**：
   - 推荐4GB以上内存
   - AI功能推荐使用NVIDIA CUDA显卡加速
5. **模型文件**：使用AI功能时需要下载相应的模型文件

## ⚠️ 注意事项

1. **DLL加载**：确保正确加载相关DLL文件
2. **权限问题**：部分功能需要管理员权限才能正常工作
3. **内存操作**：内存操作具有一定风险，请谨慎使用
4. **模型路径**：使用AI功能时，确保模型文件路径正确且使用英文目录
5. **资源文件**：使用找图、OCR等功能时，确保资源文件存在



## 🤝 贡献

欢迎提交Issue和Pull Request来帮助改进这个项目。

## 📧 联系方式

- 邮箱：7891634@qq.com
- QQ：7891634

**无忧AI综合插件** - 为开发者提供全面的技术支持！