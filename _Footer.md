## 1.Python Wordcloud Make Tools 命令手册：
    wordcloud_make.wordcloud_c(text,widths,heights,os_font_path,m_wors) -->Wordcloud.png
### 生成词云图片(中文模式)
|参数|功能|可填入的参数(类型)|默认值|
|:---:|:---:|:---:|:---:|
|text|文本接收，在这里输入需要分析的文本。|Any (str)|None|
|widths|导出图片宽度设置。|1~10000 (int)|None|
|heights|导出图片高度设置。|1~10000 (int)|None|
|os_font_path|选择操作系统|win或mac(str)|None|
|m_wors|词云图片中可以出现的最大字数。|大于1的数字(int)|None|
---
  
    wordcloud_make.wordcloud_e(text,widths,heights,m_words) -->Wordcloud.png
### 生成词云图片(英文模式)
|参数|功能|可填入的参数(类型)|默认值|
|:---:|:---:|:---:|:---:|
|text|文本接收，在这里输入需要分析的文本。|Any (str)|None|
|widths|导出图片宽度设置。|1~10000 (int)|None|
|heights|导出图片高度设置。|1~10000 (int)|None|
|m_wors|词云图片中可以出现的最大字数。|大于1的数字(int)|None|
---
    wordcloud_make.wordcloud_m(text) -->pie
### 生成扇形统计图
|参数|功能|可填入的参数(类型)|默认值|
|:---:|:---:|:---:|:---:|
|text|文本接收，在这里输入需要分析的文本。|Any (str)|None|
---
    wordcloud_make.wordcloud_cm(text,widths,heights,os_font_path,m_wors) -->Wordcloud.png/pie
### 生成词云图片（中文模式+扇形统计图）
|参数|功能|可填入的参数(类型)|默认值|
|:---:|:---:|:---:|:---:|
|text|文本接收，在这里输入需要分析的文本。|Any (str)|None|
|widths|导出图片宽度设置。|1~10000 (int)|None|
|heights|导出图片高度设置。|1~10000 (int)|None|
|os_font_path|选择操作系统|win或mac(str)|None|
|m_wors|词云图片中可以出现的最大字数。|大于1的数字(int)|None|