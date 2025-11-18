---
marp: true
theme: armandlfd-theme
math: mathjax
paginate: true
title: Theme Example
---

<!-- _class: lead -->
<!-- _paginate: false -->
# Slide Examples
Armand Losfeld - DD-MM-YY

---
# Recap

### 1. Item 1
- **bold**
  - something else
- *italic*
  - [an url](https://google.com)

### 2. Item 2
1. ~~not this one~~
2. saw that

---
# Code block

This is a *stupid* code:

```python
def main(args**):
    a = 1
    b = 2
    if a < b:
        print("a is lower than b")
    else:
        raise NotImplementedError("todo") #TODO: what should we do here?

if __name__ == "__main__":
    main()
```


---
# Small Tables

| a        | b | c                     |
|--------------|------------|----------------------------------|
| 1.5B ✅       | 8GB+       | Any modern CPU                   |          | 16GB+      | 4+ Cores (Intel i5/Ryzen 5/M1)   |         | 32GB+      | 6+ Cores (Intel i7/Ryzen 7/M2)   |  32-64GB+   | 8+ Cores (M3 Pro, Ryzen 9, i9)   |  |
| 70B ⚠️        | 64GB+      | 12+ Cores (M4 Pro, Threadripper) |        |
| 70B Vision ⚠️ | 64GB+      | 12+ Cores (M4 Pro, Threadripper) | 
| 1.671B ❌     | 512GB+     | 128+ cores (Server-only)         | 

---
# Big Tables

| Model        | RAM Needed | CPU Required                     | GPU Needed?                       | Best Use Case                               |
|--------------|------------|----------------------------------|-----------------------------------|---------------------------------------------|
| 1.5B ✅       | 8GB+       | Any modern CPU                   | ❌ No                              | Basic writing, chat, quick responses        |
| 8B ✅         | 16GB+      | 4+ Cores (Intel i5/Ryzen 5/M1)   | ❌ No                              | General reasoning, longer writing, coding   |
| 14B ✅        | 32GB+      | 6+ Cores (Intel i7/Ryzen 7/M2)   | ❌ No                              | Deeper reasoning, coding, research          |
| 32B ⚠️        | 32-64GB+   | 8+ Cores (M3 Pro, Ryzen 9, i9)   | ✅ Yes (Metal/CUDA recommended)    | Complex problem-solving, AI-assisted coding |
| 70B ⚠️        | 64GB+      | 12+ Cores (M4 Pro, Threadripper) | ✅ Yes (High VRAM GPU recommended) | Heavy AI workflows, advanced research       |
| 70B Vision ⚠️ | 64GB+      | 12+ Cores (M4 Pro, Threadripper) | ✅ Yes (Metal/CUDA recommended)    | Image analysis, AI-generated visuals        |
| 1.671B ❌     | 512GB+     | 128+ cores (Server-only)         | ✅ Must have multiple GPUs         | Cloud only — requires enterprise AI servers |

---
# Img

<div>

<img src="data/shrek.avif" width=49%>
<img src="https://focus.telerama.fr/2022/06/07/0/0/1787/1230/1200/0/60/0/56bc265_1654606579961-3-shrek200103jpg.jpg" width=49%>

</div>

![another way](data/shrek.avif)
