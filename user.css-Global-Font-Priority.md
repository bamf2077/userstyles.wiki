[<kbd>简体中文</kbd>](https://github.com/francis-zhao/user.css/wiki/user.css-全局字体优先级 "user.css 全局字体优先级")
[<kbd>`English`</kbd>](https://github.com/francis-zhao/user.css/blob/master/README.EN.md "user.css Global Font Priority")

# 索引

1. [全局思源黑体](#全局思源黑体)
    - [中文、简体中文 (中国)、简体中文 (新加坡)](#中文简体中文-中国简体中文-新加坡)
    - [繁体中文 (台湾)](#繁体中文-台湾)
    - [繁体中文 (香港)、繁体中文 (澳门)](#繁体中文-香港繁体中文-澳门)
    - [拉丁字母、西里尔字母、希腊字母](#拉丁字母西里尔字母希腊字母)
    - [阿拉伯字母、希伯来字母、泰文](#阿拉伯字母希伯来字母泰文)

2. [全局微软雅黑](#全局微软雅黑)
    - [中文、简体中文 (中国)、简体中文 (新加坡)](#中文简体中文-中国简体中文-新加坡)
    - [繁体中文 (台湾)](#繁体中文-台湾)
    - [繁体中文 (香港)、繁体中文 (澳门)](#繁体中文-香港繁体中文-澳门)
    - [拉丁字母、西里尔字母、希腊字母、阿拉伯字母、希伯来字母](#拉丁字母西里尔字母希腊字母阿拉伯字母希伯来字母)
    - [泰文](#泰文)

----

# 全局思源黑体

## 中文、简体中文 (中国)、简体中文 (新加坡)

```css
/* 无衬线字体 */
font-family: "思源黑体",
             "Noto Sans CJK SC",
             "HanHei SC",
             "方正兰亭黑_GB18030",
             "方正兰亭黑_GBK",
             -apple-system,
             BlinkMacSystemFont,
             system-ui,
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             sans-serif;

/* 衬线字体 */
font-family: "思源宋体",
             "Noto Serif CJK SC",
             "方正新书宋_GBK",
             "Source Serif Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             serif;

/* 等宽字体 */
font-family: "思源等宽",
             "Noto Sans Mono CJK SC",
             "Source Code Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             monospace;
```

## 繁体中文 (台湾)

```css
/* 无衬线字体 */
font-family: "思源黑體",
             "Noto Sans CJK TC",
             "HanHei TC",
             -apple-system,
             BlinkMacSystemFont,
             system-ui,
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             sans-serif;

/* 衬线字体 */
font-family: "思源宋體",
             "Noto Serif CJK TC",
             "Source Serif Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             serif;

/* 等宽字体 */
font-family: "思源等寬",
             "Noto Sans Mono CJK TC",
             "Source Code Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             monospace;
```

## 繁体中文 (香港)、繁体中文 (澳门)

```css
/* 无衬线字体 */
/* Google 目前并未推出“Noto Sans CJK TC”，此处仅为提前适配 */
font-family: "思源黑體 香港"
             "Noto Sans CJK HC",
             "思源黑體",
             "Noto Sans CJK TC",
             "HanHei TC",
             -apple-system,
             BlinkMacSystemFont,
             system-ui,
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             sans-serif;

/* 衬线字体 */
/* Adobe 目前并未推出“思源宋體 香港”，Google 也未推出“Noto Serif CJK HC”，此处仅为提前适配 */
font-family: "思源宋體 香港"
             "Noto Serif CJK HC",
             "思源宋體",
             "Noto Serif CJK TC",
             "Source Serif Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             serif;

/* 等宽字体 */
/* Google 目前并未推出“Noto Sans Mono CJK HC”，此处仅为提前适配 */
font-family: "思源等寬 香港",
             "Noto Sans Mono CJK HC",
             "思源等寬",
             "Noto Sans Mono CJK TC",
             "Source Code Pro",
             "思源黑體 香港"
             "Noto Sans CJK HC",
             "思源黑體",
             "Noto Sans CJK TC",
             "HanHei TC",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             monospace;
```

## 日语

```css
/* 无衬线字体 */
font-family: "源ノ角ゴシック",
             "Noto Sans CJK JP",
             "Hiragino Kaku Gothic Pro",
             -apple-system,
             BlinkMacSystemFont,
             system-ui,
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             sans-serif;

/* 衬线字体 */
font-family: "源ノ明朝",
             "Noto Serif CJK JP",
             "Source Serif Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             serif;

/* 等宽字体 */
font-family: "源ノ等幅",
             "Noto Sans Mono CJK JP"
             "Source Code Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             monospace;
```

## 韩国语 (朝鲜语)

```css
/* 无衬线字体 */
font-family: "본고딕",
             "Noto Sans CJK KR",
             "Apple Gothic",
             -apple-system,
             BlinkMacSystemFont,
             system-ui,
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             sans-serif;

/* 衬线字体 */
font-family: "본명조",
             "Noto Serif CJK KR",
             "Source Serif Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             serif;

/* 等宽字体 */
font-family: "본모노",
             "Noto Sans Mono CJK KR"
             "Source Code Pro",
             "Apple Color Emoji",
             "Segoe UI Emoji",
             "Noto Color Emoji",
             monospace;
```

## 拉丁字母、西里尔字母、希腊字母
> 已适配英语、德语、荷兰语、瑞典语、挪威语、丹麦语、冰岛语、法语、意大利语、西班牙语、葡萄牙语、罗马尼亚语、立陶宛语、拉脱维亚语、俄语、白俄罗斯语、乌克兰语、波兰语、捷克语、斯洛伐克语、保加利亚语、斯洛文尼亚语、塞尔维亚语、克罗地亚语、波斯尼亚语、希腊语、土耳其语、芬兰语、爱沙尼亚语、匈牙利语、越南语、印度尼西亚语、马来语。

## 阿拉伯字母、希伯来字母、泰文
> 已适配阿拉伯语、希伯来语、泰语


