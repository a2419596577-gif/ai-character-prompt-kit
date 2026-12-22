# 固定描述词模板 (Fixed Descriptor)

固定描述词是一句在**每条**图片 / 视频提示词里原样复用的人物描述。
它和人物设定卡、设定图一起，把人物锁成同一个人，避免每条视频换一张脸。

## 怎么写

一句话覆盖五要素，顺序固定，不要每次改措辞：

```text
[同一人物] + [身份/气质] + [标志性外貌] + [标志性服装或道具] + [画面风格]
```

英文版（多数生成模型对英文更稳）：

```text
the same [character], [defining features], [signature outfit/prop], [expression], [lighting/style]
```

## 规则

1. **原样复用**：定稿后逐字复制，不要同义改写，改一个词都可能换脸。
2. **只写不变的**：发型、服装、场景这类每条会换的，放进单条提示词，不要写进固定描述词。
3. **留一个辨识度锚点**：眼下小痣、啤酒肚、标志性道具——每条都要出现的那一个特征。
4. **先出首帧再生成视频**：用 `first-frame-checklist.md` 确认人物对了，再生成。

## 示例

拟人喜剧人物：

```text
same cartoon shark boss in a navy suit, round belly, holding a beer mug, confident grin, warm bar lighting, 3D animation style
```

虚拟真人人物（真实感靠瑕疵，不靠完美）：

```text
the same original fictional adult East Asian woman, fair skin with visible pores and fine facial hair, slight facial asymmetry, a small mole under one eye, natural makeup, candid smartphone photo look
```

## 你的固定描述词

```text
（在这里定稿，之后每条提示词都带上这一句）
```
