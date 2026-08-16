<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/b86869ed-a836-4a7f-a9cf-145b68761c62" />
<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/a659a2e5-ce14-4daf-8d32-5937ca904586" />
<html>
<body>
<!--StartFragment--><p data-start="0" data-end="75" class="PDq2pG_selectionAnchorContainer">核实后结论：你的记忆基本正确，但要加一个限定——笔必须取“包含处理后的有效K线序列”中的最高/最低分型端点；线段的结构端点则可以不是整段最高/最低点。<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></p>
<h3 data-section-id="16g9stp" data-start="77" data-end="85">原文依据</h3>
<ul data-start="87" data-end="555">
<li data-section-id="1f62lhz" data-start="87" data-end="218">
第62课规定：先处理K线包含关系，再识别顶底分型；一笔必须连接相邻的顶、底分型，顶端取顶分型最高点，底端取底分型最低点。<a data-start="149" data-end="218" rel="noopener" target="_new" class="decorated-link" href="https://chanlun108.cn/chanzhongshuochan108ke/62.html?utm_source=chatgpt.com">第62课《分型、笔与线段》</a>
</li>
<li data-section-id="155ikbn" data-start="219" data-end="305">
第69课明确说，一笔上涨要完成，必须形成顶分型。<a data-start="245" data-end="305" rel="noopener" target="_new" class="decorated-link" href="https://chanlun108.cn/chanzhongshuochan108ke/69.html?utm_source=chatgpt.com">第69课</a>
</li>
<li data-section-id="4cr90x" data-start="306" data-end="429">
第77课给出关键淘汰规则：相邻同类顶分型中，后顶更高则删除前顶；相邻同类底分型中，后底更低则删除前底。<a data-start="359" data-end="429" rel="noopener" target="_new" class="decorated-link" href="https://chanlun108.cn/chanzhongshuochan108ke/77.html?utm_source=chatgpt.com">第77课《一些概念的再分辨》</a>
</li>
<li data-section-id="1jyldz7" data-start="430" data-end="555">
第78课明确承认：线段的最高或最低点可以不在线段结构端点，并允许在以线段作为基础部件时进行最高低点标准化。<a data-start="485" data-end="555" rel="noopener" target="_new" class="decorated-link" href="https://chanlun108.cn/chanzhongshuochan108ke/78.html?utm_source=chatgpt.com">第78课《继续说线段的划分》</a>
</li>
</ul>
<p data-start="557" data-end="563">因此应区分：</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
对象 | 端点要求
-- | --
笔 | 必须是有效顶/底分型的极值；在该笔有效区间内，上笔终点为最高、下笔终点为最低
线段结构端点 | 由特征序列分型确定，未必是整段绝对最高/最低
标准化线段 | 用于中枢等上层分析时，可另取整段实际最高/最低作为抽象端点

</div></div>
<h3 data-section-id="1if61cl" data-start="715" data-end="726">对这张图的判断</h3>
<p data-start="728" data-end="768">当前对象树选中的是 <code data-start="738" data-end="742">bi</code>，所以蓝线是笔，不能拿第78课的“怪线段”规则解释。</p>
<p data-start="770" data-end="849">图中蓝色下降笔从左圈顶点开始，但右圈K线出现了更高高点，而且位于这条下降笔覆盖的时间范围内。只要右圈K线经过包含处理后仍构成有效顶分型，当前画法就一定有问题：</p>
<ul data-start="851" data-end="973">
<li data-section-id="16xesfl" data-start="851" data-end="889">
若两圈之间没有合格底分型：左圈顶应被淘汰，前一向上笔应延伸到右圈更高顶；
</li>
<li data-section-id="1k8mlt0" data-start="890" data-end="932">
若两圈之间已经存在合格底分型：应当画出“左顶→中间底→右顶”，当前算法漏掉了笔；
</li>
<li data-section-id="17ot3co" data-start="933" data-end="973">
两种情况下，都不能维持现在这条“从较低顶直接向下、途中穿过更高有效顶”的笔。
</li>
</ul>
<p data-start="975" data-end="1140">唯一可能使当前画法成立的情况是：右圈原始K线在顺序、方向相关的包含处理中被合并，最终没有形成有效顶分型。右圈附近看起来可能存在外包/包含关系，所以需要查看处理后的合成K线，而不能只比较原始K线高点。<a data-start="1074" data-end="1140" rel="noopener" target="_new" class="decorated-link" href="https://chanlun108.cn/chanzhongshuochan108ke/65.html?utm_source=chatgpt.com">第65课包含处理规则</a></p>
<p data-start="1142" data-end="1178">程序应加入以下断言，注意针对 <code data-start="1157" data-end="1170">processed_k</code>，不是原始K线：</p>
<pre class="overflow-visible! px-0!" data-start="1180" data-end="1406"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="f47e6f5e-6c74-593e-8d78-951e1238d435:0:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ2 ͼd ͼr"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="编辑代码"><div class="cm-line">up_bi:</div><div class="cm-line">  start_price == min(processed_k.low[start:end])</div><div class="cm-line">  end_price   == max(processed_k.high[start:end])</div><div class="cm-line"><br></div><div class="cm-line">down_bi:</div><div class="cm-line">  start_price == max(processed_k.high[start:end])</div><div class="cm-line">  end_price   == min(processed_k.low[start:end])</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1408" data-end="1503">另外建议保存 <code data-start="1415" data-end="1438">extreme_source_bar_id</code>：合成K线的分型时间、极值价格分别来自哪根原始K线。否则容易出现截图中这种“蓝线端点价格与同位置K线影线对不上”的显示或索引错位。</p><!--EndFragment-->
</body>
</html>核实后结论：你的记忆基本正确，但要加一个限定——笔必须取“包含处理后的有效K线序列”中的最高/最低分型端点；线段的结构端点则可以不是整段最高/最低点。

原文依据
第62课规定：先处理K线包含关系，再识别顶底分型；一笔必须连接相邻的顶、底分型，顶端取顶分型最高点，底端取底分型最低点。[第62课《分型、笔与线段》](https://chanlun108.cn/chanzhongshuochan108ke/62.html?utm_source=chatgpt.com)
第69课明确说，一笔上涨要完成，必须形成顶分型。[第69课](https://chanlun108.cn/chanzhongshuochan108ke/69.html?utm_source=chatgpt.com)
第77课给出关键淘汰规则：相邻同类顶分型中，后顶更高则删除前顶；相邻同类底分型中，后底更低则删除前底。[第77课《一些概念的再分辨》](https://chanlun108.cn/chanzhongshuochan108ke/77.html?utm_source=chatgpt.com)
第78课明确承认：线段的最高或最低点可以不在线段结构端点，并允许在以线段作为基础部件时进行最高低点标准化。[第78课《继续说线段的划分》](https://chanlun108.cn/chanzhongshuochan108ke/78.html?utm_source=chatgpt.com)

因此应区分：

对象	端点要求
笔	必须是有效顶/底分型的极值；在该笔有效区间内，上笔终点为最高、下笔终点为最低
线段结构端点	由特征序列分型确定，未必是整段绝对最高/最低
标准化线段	用于中枢等上层分析时，可另取整段实际最高/最低作为抽象端点
对这张图的判断

当前对象树选中的是 bi，所以蓝线是笔，不能拿第78课的“怪线段”规则解释。

图中蓝色下降笔从左圈顶点开始，但右圈K线出现了更高高点，而且位于这条下降笔覆盖的时间范围内。只要右圈K线经过包含处理后仍构成有效顶分型，当前画法就一定有问题：

若两圈之间没有合格底分型：左圈顶应被淘汰，前一向上笔应延伸到右圈更高顶；
若两圈之间已经存在合格底分型：应当画出“左顶→中间底→右顶”，当前算法漏掉了笔；
两种情况下，都不能维持现在这条“从较低顶直接向下、途中穿过更高有效顶”的笔。

唯一可能使当前画法成立的情况是：右圈原始K线在顺序、方向相关的包含处理中被合并，最终没有形成有效顶分型。右圈附近看起来可能存在外包/包含关系，所以需要查看处理后的合成K线，而不能只比较原始K线高点。[第65课包含处理规则](https://chanlun108.cn/chanzhongshuochan108ke/65.html?utm_source=chatgpt.com)

程序应加入以下断言，注意针对 processed_k，不是原始K线：

up_bi:
  start_price == min(processed_k.low[start:end])
  end_price   == max(processed_k.high[start:end])


down_bi:
  start_price == max(processed_k.high[start:end])
  end_price   == min(processed_k.low[start:end])

另外建议保存 extreme_source_bar_id：合成K线的分型时间、极值价格分别来自哪根原始K线。否则容易出现截图中这种“蓝线端点价格与同位置K线影线对不上”的显示或索引错位。

结论：你的判断正确，截图中的笔划分是算法错误，现已修复。
笔改为基于 processed_k 维护合法极值端点链，并在创建时强制执行上涨/下降笔区间极值断言。[engine.py (line 338)](E:/work/go/tradingview-historical-backtest/python/src/tvbt/chan/engine.py:338)
分型、笔和段新增极值来源原始 K 线字段，并贯通 Parquet、Go、OpenAPI 和 TypeScript 契约。
YL9 截图区间已修正为：57453@8552 → 57477@8578 → 57515@8527。[回归测试 (line 260)](E:/work/go/tradingview-historical-backtest/python/tests/test_chan_engine.py:260)
完整 YL9 共生成 3,024 笔，processed_k 极值违规数为 0。
线段结构端点没有套用笔的整段极值断言，相关语义已写入 [DECISIONS.md (line 45)](E:/work/go/tradingview-historical-backtest/DECISIONS.md:45)。
六个 test_chan 文件的全部测试函数均包含中文“测试内容”和“预期结果”说明。
验证结果：
Python：86 项测试通过，mypy、Ruff 通过。
Go：go test ./...、go vet ./... 通过。
Vue：类型检查通过，80 项测试通过。
OpenAPI：契约生成成功，15 个示例校验通过。
完整 AOL9 下游计算通过，但因段、中枢和信号仍采用反复全量重扫，耗时约 163 秒，这是当前明确的性能限制。
