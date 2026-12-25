<img src="assets/dusk.png" width="100%" alt="beBetterEveryday · Mobile / Full Stack / AI">

我是 **beBetterEveryday**，一名偏爱移动端的 AI 全栈工程师。写过 Java 后端和 iOS、Android 原生应用，现在常用 Flutter 做跨端产品，用 TypeScript 写工具。

## 作品选集

<table>
  <tr>
    <td width="68" align="center"><a href="https://github.com/beBetterEveryday/Kazumi-Personal"><img src="assets/kazumi.png" width="44" alt="Kazumi Personal"></a></td>
    <td><a href="https://github.com/beBetterEveryday/Kazumi-Personal"><strong>Kazumi Personal</strong></a>　<sub>Flutter</sub><br>
    基于 Kazumi 的个人定制版。挑番时可以排除看过的作品，在 iPhone 上还能用画中画接着看。</td>
  </tr>
  <tr>
    <td width="68" align="center"><a href="https://github.com/beBetterEveryday/finder-common-actions"><img src="assets/finder.png" width="44" alt="Finder Common Actions"></a></td>
    <td><a href="https://github.com/beBetterEveryday/finder-common-actions"><strong>Finder Common Actions</strong></a>　<sub>macOS</sub><br>
    给 Finder 加了三个右键操作，方便复制文件名、复制完整路径和返回上层目录。</td>
  </tr>
  <tr>
    <td width="68" align="center"><a href="https://github.com/beBetterEveryday/FindNear"><img src="assets/findnear.png" width="44" alt="FindNear"></a></td>
    <td><a href="https://github.com/beBetterEveryday/FindNear"><strong>FindNear</strong></a>　<sub>离线可用 · 停更</sub><br>
    把找房和看房安排放进一张离线清单。把租期从一年改成半年，就能看出中介费对月均开销的影响。</td>
  </tr>
  <tr>
    <td width="68" align="center"><a href="https://github.com/beBetterEveryday/responsibility-stack"><img src="assets/stack.png" width="44" alt="ResponsibilityStack"></a></td>
    <td><a href="https://github.com/beBetterEveryday/responsibility-stack"><strong>ResponsibilityStack</strong></a>　<sub>已归档</sub><br>
    人和 AI 同时改了一个文件，怎样只撤回出错的那一段？这个实验记录代码变化，尝试按片段回退。</td>
  </tr>
</table>

## 一个容易被忽略的细节

> 昨天看到第 4 集的第 12 分钟。今天片源在列表最前面插了一条预告，点「继续观看」会播哪一集？

如果只记住列表里的第几个视频，就可能把昨天的进度套到第 3 集。我的做法是先找原来的播放地址，找不到才按明确的集号匹配。两者都无法确认时，就让用户重新选集。

和 AI 一起写代码时，我会先把这样的场景讲清楚，再让它帮忙找反例、补测试，最后拿起手机亲手试一遍。

[看续播逻辑的设计](https://github.com/beBetterEveryday/Kazumi-Personal/blob/main/docs/specs/episode-playback.md) · [看对应的回归测试](https://github.com/beBetterEveryday/Kazumi-Personal/blob/main/test/playback_audit_test.dart)
