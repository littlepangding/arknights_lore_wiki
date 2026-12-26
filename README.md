# 明日方舟剧情 Wiki

| :warning: 注意！本页面是利用LLM阅读总结明日方舟剧情原文生成，具体方法请看repo的PR history或者b站视频：[BV1gdJ7zqESe](https://www.bilibili.com/video/BV1gdJ7zqESe/)         |
|:----------------------------|
| 虽然在生成的过程中已尽量避免，但是错误，幻觉等等仍然无法完全避免。所以本页面内容以娱乐为主，切勿当成一手来源。发现错误请open issue或者b站私信作者进行修改。|


## 阅读入口

- [最新角色数据](data/char_v3/) · [最新活动与密录数据](data/stories/)
- [角色总表（展示页）](docs/char_index.md) · [活动总表（展示页）](docs/story_index.md)

`data/` 保存已发布的 Wiki 文本；`data/provenance/` 保存每页、每句对应的官方原文出处（JSON）；`docs/` 保存 Markdown 展示页与索引。自 2026-12-23 起，展示页已与 `data/` 全部同步。

## 2026-12-26 · 补齐原文出处

本次没有新增剧情，补齐了 12-23 翻新时没有覆盖到的部分，现在全部剧情 Wiki（496 页）和角色主页（940 页）都带逐句的原文出处。

- **剧情 Wiki 与角色活动总结**：2026-09 以后加入的 20 篇（活动《月行水上》《昨日海》《时间啊，向前！》《星星不愿入睡》和 16 篇干员密录）按 12-23 的同一流程依据原文重新生成，共 20 页剧情 Wiki、约 180 个角色活动总结块。《月行水上》此前没有角色活动总结，这次补上。
- **8 个配角主页**：奥马尔·蒙大拿、安托、卡洛斯、鲁迪、米歇尔、弃械、薇卡、希斯此前没有可用的输入而未重新生成，这次依据提到他们的原文重新生成。
- **出处格式**：`data/provenance/` 中每条出处新增 `document_id`（官方文档的稳定 ID）。原有的 `file` 字段是审校时导出的文件序号，换资料包后会变，`document_id` 不会变，以后以它为准。
- **质量核对**：新生成部分由另一个模型独立盲审，抽检 6 页剧情 Wiki、14 个角色活动总结块（1,716 条论断）和全部 8 个配角主页（190 条论断），确认错误分别为每百条 0.35 和 0.53，均为中低严重度，已全部修正并经独立复核。
- **身份更正**：《女巫夜话》中的"艾琳"是巫女林从前的厨房女工，没有依据认定她就是蓝卡坞场记艾琳·亨特，原先挂在艾琳·亨特页面下的该篇总结已移除。
- **与剧情知识图谱交叉核对**：把 911 个角色主页的"相关人物"（6,977 条）逐条与独立抽取的剧情知识图谱对照，两边不一致时回原文判断。修正角色主页 47 页：约 30 处事实错误（如凯尔希页把博士的旧代号"预言家"安到普瑞赛斯身上；雪雉页把《洪炉示岁》剧中剧的情节当成真实经历；"云母"与"绮良"、"艾莉亚"与"深靛"、"奎萨辛娜"与"闪灵"被当成两人），以及约 20 处引用行号不准。所有修改经独立复核。
- **身份调整**：《登临意》中的"棋客"就是望（他自己和自己下棋，自称"要分胜负的，是我与我"），棋客页并入望页；《丛林症结》中在多索雷斯长大的佩洛留学生阿尔瓦与酸糖密录《一面墙》中的涂鸦选手阿尔瓦是同名的两个人，拆为两页（新页"阿尔瓦（多索雷斯留学生）"）。三页重新生成并经盲审与复核。

## 2026-12-23 · 全面翻新数据源

本次没有新增剧情，而是把整套数据源从头翻新：剧情 Wiki、角色活动总结和角色主页全部依据官方原文重新生成，每一句都标注了原文出处，并逐层做了核对。

### 重新生成了什么

- **剧情 Wiki**：重新生成 476 页（2026-09 之前生成的全部活动、主线和干员密录）；此后生成的 20 页本已经过逐条核对，保持不变。
- **角色活动总结**（各角色主页依据的"角色 × 活动"总结）：按活动重新生成，共 3,532 个块。生成时一次读完整个活动的原文，先写剧情 Wiki，再为该活动中的每个角色写总结，篇幅按角色在该活动中的戏份确定。
- **角色主页**：932 页依据官方档案和已核实的活动总结重新生成，不再参考旧页面。
- **原文出处**：新增 `data/provenance/`，记录每段文字对应的官方原文文件和行号，方便核对。

### 修正了哪些系统性问题

- **角色身份**：整理了一份统一的身份表，把代号、本名、异格名、称号、伪装名、剧情中的称呼对应到同一个人。过去以本名出场的角色（如出苍白海中的伊西多＝棘刺、崔林特尔梅之金中的费德里科＝送葬人、银心湖列车中的恩希欧迪斯＝银灰）会漏掉相关活动，这次全部补上。
- **同名不同人**：区分了泡影国将军月见夜与 A6 小队的月见夜、三个不同的吉拉、近卫局的盾卫与整合运动的盾卫等；"赦罪师""天灾信使""医生"等泛称不再被当成某个具体角色。
- **重复页面**：同一人物原有两个页面的（如叶莉莎与叶莉萨维塔·拉齐萨拉、森内彻与松桐、Mantra 与真言）合并为一页，删除 34 个重复页和 2 个内容损坏的页面。
- **别名表**：`data/char_alias.txt` 按身份表重建，从 283 行扩充到 942 行；删除了核实为错误或仅为一次性称呼的别名。

### 质量核对

每一阶段生成后都由另一个模型独立抽检，逐条对照原文：

| 内容 | 抽检规模 | 确认错误（每百条论断） | 旧版 |
| --- | --- | --- | --- |
| 剧情 Wiki + 角色活动总结 | 171 份、9,080 条 | 0.30 | 剧情 Wiki 8.4、活动总结 10.9 |
| 角色主页 | 99 页、11,463 条 | 0.42（抽检发现的问题已全部修正并复核） | 7.2 |

错误率大幅下降，但仍不是零，内容依然以娱乐为主，发现错误欢迎 open issue。

## 2026-12-14 · 岁家排行修正

修正岁兽碎片（岁家兄弟姐妹）的排行与称呼错误（例如颉应为老五、三姐），涉及以下剧情与角色页面。

- 剧情：[登临意](data/stories/act23side.txt)、[相见欢](data/stories/act40side.txt)、[辞岁行](data/stories/act49side.txt)、[终局](data/stories/story_wang_set_1.txt)
- 角色：[左乐](data/char_v3/char_4121_zuole.txt)、[矩](data/char_v3/char_4221_ju.txt)、[方](data/char_v3/extended_char_fang.txt)、[后兽](data/char_v3/extended_char_hou_shou.txt)、[颉](data/char_v3/extended_char_jie.txt)、[均](data/char_v3/extended_char_jun.txt)、[老天师](data/char_v3/extended_char_lao_tian_shi.txt)、[莫佚](data/char_v3/extended_char_mo_yi.txt)、[睚](data/char_v3/extended_char_ya.txt)、[易](data/char_v3/extended_char_yi.txt)

## 2026-12-03 · 星星不愿入睡

新增活动 [星星不愿入睡](data/stories/act56side.txt) 的剧情总结，补充 4 篇干员密录，新建或增量更新相关人物页面，并更新人物别名。下列页面链接均指向当前版本（已包含 2026-12-23 的翻新）；当时单独建立、后来合并的页面，链接到合并后的页面。

### 新增活动／密录

| 类型 | 名称 | 相关干员 |
| --- | --- | --- |
| 活动剧情 | [星星不愿入睡](data/stories/act56side.txt) | — |
| 干员密录 | [幸运口味冰激凌](data/stories/story_buildr_set_2.txt) | 青枳 |
| 干员密录 | [拂晓的乐声](data/stories/story_ctable_set_2.txt) | 晓歌 |
| 干员密录 | [星空下的归途](data/stories/story_renatu_set_1.txt) | 初旬 |
| 干员密录 | [有用无用](data/stories/story_windft_set_2.txt) | 掠风 |

### 新增角色页面（21 份）

- [莫菲丝](data/char_v3/char_4152_morphs.txt)
- [罗兰](data/char_v3/char_4240_roland.txt)
- [初旬](data/char_v3/char_4241_renatu.txt)
- [奥马尔·蒙大拿](data/char_v3/extended_char_18f56a.txt)
- [阿奇](data/char_v3/extended_char_a_qi.txt)
- [甘特夫人](data/char_v3/extended_char_gan_te_fu_ren.txt)
- [胡安](data/char_v3/extended_char_hu_an.txt)
- [卡洛斯](data/char_v3/extended_char_ka_luo_si.txt)
- [柯迪](data/char_v3/extended_char_ke_di.txt)
- [拉尔森](data/char_v3/extended_char_la_er_sen.txt)
- [老甘特](data/char_v3/extended_char_lao_gan_te.txt)
- [里奥](data/char_v3/extended_char_li_ao.txt)
- [鲁迪](data/char_v3/extended_char_lu_di.txt)
- [玛吉奶奶](data/char_v3/extended_char_ma_ji_nai_nai.txt)
- [梅森叔](data/char_v3/extended_char_mei_sen_shu.txt)
- [梅维](data/char_v3/extended_char_mei_wei.txt)
- [米歇尔](data/char_v3/extended_char_mi_xie_er.txt)
- [威廉叔](data/char_v3/extended_char_wei_lian_shu.txt)
- [沃尔夫](data/char_v3/extended_char_wo_er_fu.txt)
- [西蒙](data/char_v3/extended_char_xi_meng.txt)
- [希斯](data/char_v3/extended_char_xi_si.txt)

### 增量更新角色页面（16 份）

- [推进之王](data/char_v3/char_112_siege.txt)
- [爱丽丝](data/char_v3/char_338_iris.txt)
- [锡兰](data/char_v3/char_348_ceylon.txt)
- [贾维](data/char_v3/char_349_chiave.txt)
- [贝娜](data/char_v3/char_369_bena.txt)
- [白铁](data/char_v3/char_4072_ironmn.txt)
- [凯瑟琳](data/char_v3/char_4162_cathy.txt)
- [可露希尔](data/char_v3/char_4228_closur.txt)
- [掠风](data/char_v3/char_433_windft.txt)
- [豆苗](data/char_v3/char_452_bstalk.txt)
- [青枳](data/char_v3/char_488_buildr.txt)
- [休谟斯](data/char_v3/char_491_humus.txt)
- [晓歌](data/char_v3/char_497_ctable.txt)
- [博士](data/char_v3/extended_char_bo_shi.txt)
- [茉莉](data/char_v3/extended_char_mo_li.txt)
- [依娜姆](data/char_v3/extended_char_yi_na_mu.txt)

## 2026-11-02 · 时间啊，向前！

新增活动 [时间啊，向前！](data/stories/act55side.txt) 的剧情总结，补充 5 篇干员密录，新建或增量更新相关人物页面，并更新人物别名。下列页面链接均指向当前版本（已包含 2026-12-23 的翻新）；当时单独建立、后来合并的页面，链接到合并后的页面。

### 新增活动／密录

| 类型 | 名称 | 相关干员 |
| --- | --- | --- |
| 活动剧情 | [时间啊，向前！](data/stories/act55side.txt) | — |
| 干员密录 | [赏金猎人转行后](data/stories/story_blkngt_set_2.txt) | 夜半 |
| 干员密录 | [无名尸](data/stories/story_dminon_set_1.txt) | 国度 |
| 干员密录 | [破土而出](data/stories/story_jcinta_set_1.txt) | 嘉辛塔 |
| 干员密录 | [河水流向眼睛](data/stories/story_phonor_set_1.txt) | PhonoR-0 |
| 干员密录 | [体面的本分](data/stories/story_talr_set_1.txt) | 裁度 |

### 新增角色页面（16 份）

- [冻河](data/char_v3/char_4244_tocka.txt)
- [奥尔佳](data/char_v3/char_4245_alga.txt)
- [国度](data/char_v3/char_4246_dminon.txt)
- [塔露拉](data/char_v3/char_4247_oxi.txt)
- [阿格拉娅](data/char_v3/extended_char_a_ge_la_ya.txt)
- [奥列格](data/char_v3/extended_char_ao_lie_ge.txt)
- [奥妮拉](data/char_v3/extended_char_ao_ni_la.txt)
- [卡特琳娜·佐洛塔列娃](data/char_v3/extended_char_df664e.txt)
- [卡德尔](data/char_v3/extended_char_ka_de_er.txt)
- [拉夫连](data/char_v3/extended_char_la_fu_lian.txt)
- [罗季昂](data/char_v3/extended_char_luo_ji_ang.txt)
- [塔拉斯](data/char_v3/extended_char_ta_la_si.txt)
- [塔伊西亚](data/char_v3/extended_char_ta_yi_xi_ya.txt)
- [瓦莲汀](data/char_v3/extended_char_wa_lian_ting.txt)
- [谢尔戈](data/char_v3/extended_char_xie_er_ge.txt)
- [雅罗米尔](data/char_v3/extended_char_ya_luo_mi_er.txt)

### 增量更新角色页面（34 份）

- [阿米娅](data/char_v3/char_002_amiya.txt)
- [凯尔希](data/char_v3/char_003_kalts.txt)
- [陈](data/char_v3/char_010_chen.txt)
- [凛冬](data/char_v3/char_115_headbr.txt)
- [弑君者](data/char_v3/char_1502_crosly.txt)
- [赫拉格](data/char_v3/char_188_helage.txt)
- [真理](data/char_v3/char_195_glassb.txt)
- [PhonoR-0](data/char_v3/char_4136_phonor.txt)
- [电弧](data/char_v3/char_4195_radian.txt)
- [真言](data/char_v3/char_4204_mantra.txt)
- [折桠](data/char_v3/char_4207_branch.txt)
- [伯塔尼](data/char_v3/char_4223_botany.txt)
- [嘉辛塔](data/char_v3/char_4237_jcinta.txt)
- [夜半](data/char_v3/char_476_blkngt.txt)
- [阿洛伊泽·戈尔奇科娃](data/char_v3/extended_char_292b3c.txt)
- [瓦西里·戈尔奇科夫](data/char_v3/extended_char_68764b.txt)
- [伊斯拉姆·维特](data/char_v3/extended_char_8af9ec.txt)
- [阿纳托利·斯维特拉诺夫·卜捷里宁](data/char_v3/extended_char_abcfc3.txt)
- [安托沙](data/char_v3/extended_char_an_tuo_sha.txt)
- [博士](data/char_v3/extended_char_bo_shi.txt)
- [斯乔帕·拉辛](data/char_v3/extended_char_dfa58c.txt)
- [九](data/char_v3/extended_char_jiu.txt)
- [科西切](data/char_v3/extended_char_ke_xi_qie.txt)
- [雷德](data/char_v3/extended_char_lei_de.txt)
- [雷尔金](data/char_v3/extended_char_lei_er_jin.txt)
- [米拉娜](data/char_v3/extended_char_c9a17c.txt)
- [纳斯塔霞](data/char_v3/extended_char_na_si_ta_xia.txt)
- [尼克托](data/char_v3/extended_char_ni_ke_tuo.txt)
- [斯韦特兰纳](data/char_v3/extended_char_si_wei_te_lan_na.txt)
- [翁贝托](data/char_v3/extended_char_weng_bei_tuo.txt)
- [希尔达](data/char_v3/extended_char_xi_er_da.txt)
- [西尔卡](data/char_v3/extended_char_xi_er_ka.txt)
- [叶甫根尼](data/char_v3/extended_char_ye_fu_gen_ni.txt)
- [叶莉萨维塔·拉齐萨拉](data/char_v3/extended_char_e0924e.txt)

## 2026-10-10 · 昨日海

新增活动 [昨日海](data/stories/act52side.txt) 的剧情总结，补充 4 篇干员密录，新建或增量更新相关人物页面，并更新人物别名。下列页面链接均指向当前版本（已包含 2026-12-23 的翻新）；当时单独建立、后来合并的页面，链接到合并后的页面。

### 新增活动／密录

| 类型 | 名称 | 相关干员 |
| --- | --- | --- |
| 活动剧情 | [昨日海](data/stories/act52side.txt) | — |
| 干员密录 | [一个没有家主的家族](data/stories/story_demetr_set_1.txt) | 贝洛内 |
| 干员密录 | [春日序曲](data/stories/story_liesel_set_1.txt) | 复奏 |
| 干员密录 | [女巫夜话](data/stories/story_nights_set_2.txt) | 夜烟 |
| 干员密录 | [X103号模块](data/stories/story_udflow_set_1.txt) | 深巡 |

### 新增角色页面（24 份）

- [德·托莱多](data/char_v3/char_393_toledo.txt)
- [克莱门莎](data/char_v3/char_4231_clemnt.txt)
- [旅骨](data/char_v3/char_4232_hbound.txt)
- [阿奎拉](data/char_v3/extended_char_a_kui_la.txt)
- [艾达](data/char_v3/extended_char_ai_da.txt)
- [艾琳·亨特](data/char_v3/extended_char_d65a97.txt)
- [班杰明议员](data/char_v3/extended_char_ban_jie_ming_yi_yuan.txt)
- [大女巫格兰特](data/char_v3/extended_char_da_nv_wu_ge_lan_te.txt)
- [德鲁莎](data/char_v3/extended_char_de_lu_sha.txt)
- [斐戴拉](data/char_v3/extended_char_fei_dai_la.txt)
- [盖乌斯](data/char_v3/extended_char_gai_wu_si.txt)
- [格雷科](data/char_v3/extended_char_ge_lei_ke.txt)
- [卡卢索](data/char_v3/extended_char_ka_lu_suo.txt)
- [康妮](data/char_v3/extended_char_kang_ni.txt)
- [鲁菲纳](data/char_v3/extended_char_lu_fei_na.txt)
- [洛可](data/char_v3/extended_char_luo_ke.txt)
- [马赛拉](data/char_v3/extended_char_ma_sai_la.txt)
- [米拉](data/char_v3/extended_char_mi_la.txt)
- [南多](data/char_v3/extended_char_nan_duo.txt)
- [萨尔瓦多](data/char_v3/extended_char_sa_er_wa_duo.txt)
- [苏菲](data/char_v3/extended_char_su_fei.txt)
- [塔西塔](data/char_v3/extended_char_ta_xi_ta.txt)
- [瓦列里奥](data/char_v3/extended_char_wa_lie_li_ao.txt)
- [小柏莎](data/char_v3/extended_char_xiao_bai_sha.txt)

### 增量更新角色页面（13 份）

- [夜烟](data/char_v3/char_141_nights.txt)
- [艾丽妮](data/char_v3/char_4009_irene.txt)
- [复奏](data/char_v3/char_4031_liesel.txt)
- [贝洛内](data/char_v3/char_4037_demetr.txt)
- [深巡](data/char_v3/char_4137_udflow.txt)
- [乌尔比安](data/char_v3/char_4145_ulpia.txt)
- [伺夜](data/char_v3/char_427_vigil.txt)
- [歌蕾蒂娅](data/char_v3/char_474_glady.txt)
- [贝纳尔多·贝洛内](data/char_v3/extended_char_55896c.txt)
- [奥卢斯](data/char_v3/extended_char_ao_lu_si.txt)
- [赫拉提娅](data/char_v3/extended_char_he_la_ti_ya.txt)
- [玛利图斯](data/char_v3/extended_char_ma_li_tu_si.txt)
- [圣徒卡门](data/char_v3/extended_char_sheng_tu_ka_men.txt)

## 2026-09-16 · 月行水上

新增《明日方舟》与《女神异闻录3 Reload》联动活动 [月行水上](data/stories/act54side.txt) 的剧情总结，明确承接 [众生行记](data/stories/act42side.txt)，补充联动角色与相关设定说明。同时补充 3 篇干员密录、32 份人物页面及配套提示词，并更新人物别名。下列“新增”指首次建立独立页面，包含此前已在剧情中登场的人物。

### 新增活动／密录

| 类型 | 名称 | 相关干员 |
| --- | --- | --- |
| 活动剧情 | [月行水上](data/stories/act54side.txt) | — |
| 干员密录 | [砸碎一抹微笑](data/stories/story_graceb_set_1.txt) | 聆音 |
| 干员密录 | [被抗拒者](data/stories/story_hadiya_set_2.txt) | 哈蒂娅 |
| 干员密录 | [在干净明亮的夜晚](data/stories/story_phenxi_set_2.txt) | 菲亚梅塔 |

### 新增角色页面（14 份）

- [结城理](data/char_v3/char_4217_makoto.txt)
- [埃癸斯](data/char_v3/char_4218_aigis.txt)
- [岳羽由加莉](data/char_v3/char_4219_yukari.txt)
- [虎狼丸](data/char_v3/char_4220_kormr.txt)
- [菲利切·高丢](data/char_v3/extended_char_96e16f.txt)
- [吉阿达](data/char_v3/extended_char_ji_a_da.txt)
- [卡拉](data/char_v3/extended_char_ka_la.txt)
- [凯拉](data/char_v3/extended_char_kai_la.txt)
- [珀拉](data/char_v3/extended_char_po_la.txt)
- [裘里奥](data/char_v3/extended_char_qiu_li_ao.txt)
- [山岸风花](data/char_v3/extended_char_shan_an_feng_hua.txt)
- [天田乾](data/char_v3/extended_char_tian_tian_qian.txt)
- [维韦塔](data/char_v3/extended_char_wei_wei_ta.txt)
- [伊蒂达](data/char_v3/extended_char_yi_di_da.txt)

### 增量更新角色页面（18 份）

- [阿米娅](data/char_v3/char_002_amiya.txt)
- [崖心](data/char_v3/char_173_slchan.txt)
- [翎羽](data/char_v3/char_192_falco.txt)
- [安德切尔](data/char_v3/char_211_adnach.txt)
- [莫斯提马](data/char_v3/char_213_mostma.txt)
- [菲亚梅塔](data/char_v3/char_300_phenxi.txt)
- [哈蒂娅](data/char_v3/char_394_hadiya.txt)
- [特米米](data/char_v3/char_411_tomimi.txt)
- [聆音](data/char_v3/char_4187_graceb.txt)
- [蕾缪安](data/char_v3/char_4193_lemuen.txt)
- [信仰搅拌机](data/char_v3/char_4194_rmixer.txt)
- [安多恩](data/char_v3/extended_char_an_duo_en.txt)
- [奥罗拉](data/char_v3/extended_char_ao_luo_la.txt)
- [博士](data/char_v3/extended_char_bo_shi.txt)
- [梵里妮](data/char_v3/extended_char_fan_li_ni.txt)
- [潘格尼尼](data/char_v3/extended_char_pan_ge_ni_ni.txt)
- [薇尔丽芙](data/char_v3/extended_char_wei_er_li_fu.txt)
- [伊万杰利斯塔十一世](data/char_v3/extended_char_yi_wan_jie_li_si_ta_shi_yi_shi.txt)

## 2026-08-06 · 直到大地变成一颗酸橙

新增活动剧情与 5 篇干员密录，补充 26 份人物页面、配套提示词及人物别名。

### 新增活动／密录

| 类型 | 名称 | 相关干员 |
| --- | --- | --- |
| 活动剧情 | [直到大地变成一颗酸橙](data/stories/act53side.txt) | — |
| 干员密录 | [不是盥洗室！](data/stories/story_confes_set_1.txt) | CONFESS-47 |
| 干员密录 | [有始有终](data/stories/story_mitm_set_2.txt) | 渡桥 |
| 干员密录 | [心火](data/stories/story_nymph_set_2.txt) | 妮芙 |
| 干员密录 | [红气球，蓝气球](data/stories/story_skybx_set_1.txt) | 天空盒 |
| 干员密录 | [嗝尽所能](data/stories/story_tmslot_set_1.txt) | 时隙 |

### 新增角色页面（13 份）

- [珊比](data/char_v3/char_4235_thumpy.txt)
- [时隙](data/char_v3/char_4236_tmslot.txt)
- [嘉辛塔](data/char_v3/char_4237_jcinta.txt)
- [高登·谭农](data/char_v3/char_4213_skybx.txt)
- [阿什顿](data/char_v3/extended_char_a_shen_dun.txt)
- [齐提特-努库尔提](data/char_v3/extended_char_af1722.txt)
- [巴尼特](data/char_v3/extended_char_ba_ni_te.txt)
- [莉丝](data/char_v3/extended_char_li_si.txt)
- [玛蒂娜](data/char_v3/extended_char_ma_di_na.txt)
- [皮塔](data/char_v3/extended_char_pi_ta.txt)
- [乌露露](data/char_v3/extended_char_wu_lu_lu.txt)
- [伊娜拉](data/char_v3/extended_char_yi_na_la.txt)
- [一撮毛](data/char_v3/extended_char_yi_zuo_mao.txt)

### 增量更新角色页面（13 份）

- [凯尔希](data/char_v3/char_003_kalts.txt)
- [华法琳](data/char_v3/char_171_bldsk.txt)
- [安洁莉娜](data/char_v3/char_291_aglina.txt)
- [赫德雷](data/char_v3/char_4088_hodrer.txt)
- [医生](data/char_v3/char_4125_rdoc.txt)
- [妮芙](data/char_v3/char_4146_nymph.txt)
- [渡桥](data/char_v3/char_4147_mitm.txt)
- [CONFESS-47](data/char_v3/char_4188_confes.txt)
- [可露希尔](data/char_v3/char_4228_closur.txt)
- [埃芒加德](data/char_v3/extended_char_ai_mang_jia_de.txt)
- [博士](data/char_v3/extended_char_bo_shi.txt)
- [古斯塔夫](data/char_v3/extended_char_gu_si_ta_fu.txt)
- [克伦妮](data/char_v3/extended_char_ke_lun_ni.txt)

## 2026-07-21 · 人物资料补充

补充《沉沦者的黑流树海》及其后日谈相关信息：

- [米格鲁](data/char_v3/char_122_beagle.txt)：补充与卡德霍的联系，以及通过小树感知外界的状态。
- [谬因](data/char_v3/char_4229_aphris.txt)：补充 Theory-4、生命形式变化与后日谈相关信息。

## 2026-07-11

### 新增 活动/密录
- [丛林症结](docs/stories/act21mini.md)
- [泡影苍霆](docs/stories/act50side.md)
- [小队的盾牌](docs/stories/story_beagle_set_1.md)(米格鲁)
- [在玻利瓦尔以外](docs/stories/story_doberm_set_1.md)(杜宾)
- [蒙眬](docs/stories/story_kroos2_set_1.md)(寒芒克洛丝)
- [第一道伤疤](docs/stories/story_rfalcn_set_2.md)(红隼)
- [顶峰之景](docs/stories/story_surfer_set_1.md)(寻澜)
- [昨日已死](docs/stories/story_tanya_set_1.md)(裂响)
- [号外！号外！](docs/stories/story_turdus_set_1.md)(乌啾)

### 新增 角色
- [谬因](docs/char_v3/char_4229_aphris.md)
- [佩德洛](docs/char_v3/char_4234_pedro.md)
- [妮娜](docs/char_v3/extended_char_5ad787.md)
- [雷狼龙](docs/char_v3/extended_char_a790d6.md)
- [阿尔瓦](docs/char_v3/extended_char_a_er_wa.md)
- [阿蜜](docs/char_v3/extended_char_a_mi.md)
- [阿尹](docs/char_v3/extended_char_a_yin.md)
- [巴列罗](docs/char_v3/extended_char_ba_lie_luo.md)
- [斑弥罗](docs/char_v3/extended_char_ban_mi_luo.md)
- [宝巫迦](docs/char_v3/extended_char_bao_wu_jia.md)
- [格瑞斯教官](docs/char_v3/extended_char_ge_rui_si_jiao_guan.md)
- [汉科](docs/char_v3/extended_char_han_ke.md)
- [吉莉安](docs/char_v3/extended_char_ji_li_an.md)
- [卡梅洛](docs/char_v3/extended_char_ka_mei_luo.md)
- [路基娜](docs/char_v3/extended_char_lu_ji_na.md)
- [马丁](docs/char_v3/extended_char_ma_ding.md)
- [王酋](docs/char_v3/extended_char_wang_qiu.md)
- [亚娜](docs/char_v3/extended_char_ya_na.md)
- [义经](docs/char_v3/extended_char_yi_jing.md)
- [政宗](docs/char_v3/extended_char_zheng_zong.md)

### 更新 角色
- [Mechanist](docs/char_v3/char_610_acfend.md)
- [“桥夹”克里夫](docs/char_v3/extended_char_c22eac.md)
- [乌啾](docs/char_v3/char_4224_turdus.md)
- [乌有](docs/char_v3/char_455_nothin.md)
- [克洛丝](docs/char_v3/char_124_kroos.md)
- [凛冬](docs/char_v3/char_115_headbr.md)
- [米拉娜](docs/char_v3/extended_char_c9a17c.md)
- [龙舌兰](docs/char_v3/char_486_takila.md)
- [寻澜](docs/char_v3/char_4052_surfer.md)
- [月见夜](docs/char_v3/char_283_midn.md)
- [杜宾](docs/char_v3/char_130_doberm.md)
- [梓兰](docs/char_v3/char_278_orchid.md)
- [炎熔](docs/char_v3/char_121_lava.md)
- [烈夏](docs/char_v3/char_194_leto.md)
- [瑭雅](docs/char_v3/extended_char_tang_ya.md)
- [空爆](docs/char_v3/char_282_catap.md)
- [米格鲁](docs/char_v3/char_122_beagle.md)
- [红隼](docs/char_v3/char_4023_rfalcn.md)
- [芙蓉](docs/char_v3/char_120_hibisc.md)
- [芬](docs/char_v3/char_123_fang.md)
- [马特奥](docs/char_v3/extended_char_ma_te_ao.md)
- [绩](docs/char_v3/extended_char_ji.md)

## 2026-05-07

### 新增 活动/密录
- [相变临界](docs/stories/main_17.md)
- [循环](docs/stories/story_headb2_set_1.md)(凛冬)
- [明日之前](docs/stories/story_folnic_set_1.md)(煌)
- [去荒野的路](docs/stories/story_hadiya_set_1.md)(哈蒂娅)
- [分身有术](docs/stories/story_closur_set_1.md)(可露希尔)
### 新增 角色
- [可露希尔](docs/char_v3/char_4228_closur.md)
- [阿洛伊泽·戈尔奇科娃](docs/char_v3/extended_char_292b3c.md)
- [阿纳托利·斯维特拉诺夫·卜捷里宁](docs/char_v3/extended_char_abcfc3.md)
- [斯韦特兰纳](docs/char_v3/extended_char_si_wei_te_lan_na.md)
- [斯乔帕·拉辛](docs/char_v3/extended_char_68764b.md)
- [西尔卡](docs/char_v3/extended_char_xi_er_ka.md)
- [叶甫根尼](docs/char_v3/extended_char_ye_fu_gen_ni.md)
- [瑭雅](docs/char_v3/extended_char_tang_ya.md)
- [纳杰日达](docs/char_v3/extended_char_na_jie_ri_da.md)
- [艾丽塔·瓦卢耶娃](docs/char_v3/extended_char_c9a17c.md)
- [克利姆·瓦卢耶夫](docs/char_v3/extended_char_6a2d01.md)
- [纳斯塔霞](docs/char_v3/extended_char_na_si_ta_xia.md)
- [叶莉莎](docs/char_v3/extended_char_e0924e.md)
- [瓦西里·戈尔奇科夫](docs/char_v3/extended_char_68764b.md)
- [米拉娜](docs/char_v3/extended_char_c9a17c.md)

### 更新 角色
- [阿米娅](docs/char_v3/char_002_amiya.md)
- [凯尔希](docs/char_v3/char_003_kalts.md)
- [Mon3tr](docs/char_v3/char_4179_monstr.md)
- [弑君者](docs/char_v3/char_1502_crosly.md)
- [赫拉格](docs/char_v3/char_188_helage.md)
- [电弧](docs/char_v3/char_4195_radian.md)
- [博士](docs/char_v3/extended_char_bo_shi.md)
- [普瑞赛斯](docs/char_v3/extended_char_pu_rui_sai_si.md)
- [伊利亚](docs/char_v3/extended_char_yi_li_ya.md)
- [希尔达](docs/char_v3/extended_char_xi_er_da.md)
- [塔露拉](docs/char_v3/char_4247_oxi.md)
- [雷德](docs/char_v3/extended_char_lei_de.md)
- [费奥多尔](docs/char_v3/char_4244_tocka.md)

## 2026-04-08

### 新增 活动/密录
- [人们，我们](docs/stories/act51side.md)
- [发声](docs/stories/story_botany_set_1.md)
- [止痛药](docs/stories/story_branch_set_1.md)
- [欲摘其冠](docs/stories/story_crosly_set_1.md)
- [覆录](docs/stories/story_wintim_set_1.md)
### 新增 角色
- [伯塔尼](docs/char_v3/char_4223_botany.md)
- [乌啾](docs/char_v3/char_4224_turdus.md)
- [安托沙](docs/char_v3/extended_char_an_tuo_sha.md)
- [奥尔佳](docs/char_v3/char_4245_alga.md)
- [巴普洛维奇](docs/char_v3/extended_char_ba_pu_luo_wei_qi.md)
- [法杰伊](docs/char_v3/extended_char_fa_jie_yi.md)
- [费奥多尔](docs/char_v3/char_4244_tocka.md)
- [格罗莫夫](docs/char_v3/extended_char_ge_luo_mo_fu.md)
- [拉列亚](docs/char_v3/extended_char_la_lie_ya.md)
- [列昂尼德](docs/char_v3/extended_char_lie_ang_ni_de.md)
- [马特维](docs/char_v3/extended_char_ma_te_wei.md)
- [尼卡](docs/char_v3/extended_char_ni_ka.md)
- [帕夫洛男爵](docs/char_v3/extended_char_pa_fu_luo_nan_jue.md)
- [特里波列夫公爵](docs/char_v3/extended_char_te_li_bo_lie_fu_gong_jue.md)
- [瓦尔瓦拉](docs/char_v3/extended_char_wa_er_wa_la.md)
- [瓦西里](docs/char_v3/extended_char_68764b.md)
- [沃伦佐娃伯爵夫人](docs/char_v3/extended_char_wo_lun_zuo_wa_bo_jue_fu_ren.md)
- [叶列梅](docs/char_v3/extended_char_ye_lie_mei.md)
- [尤拉](docs/char_v3/extended_char_you_la.md)

### 更新 角色
- [凛冬](docs/char_v3/char_115_headbr.md)
- [弑君者](docs/char_v3/char_1502_crosly.md)
- [烈夏](docs/char_v3/char_194_leto.md)
- [真理](docs/char_v3/char_195_glassb.md)
- [古米](docs/char_v3/char_196_sunbr.md)
- [早露](docs/char_v3/char_197_poca.md)
- [坚雷](docs/char_v3/char_260_durnar.md)
- [苦艾](docs/char_v3/char_405_absin.md)
- [伊斯拉姆·维特](docs/char_v3/extended_char_8af9ec.md)

## 2026-03-11

### 新增 活动/密录
- [十字路口](docs/stories/act20mini.md)
- [鬼的逮捕令](docs/stories/story_gyuki_set_1.md)
- [阴谋](docs/stories/story_hmau_set_2.md)
- [A6成立的那一天](docs/stories/story_orchid_set_2.md)
- [茧房](docs/stories/story_popka_set_2.md)
### 新增 角色
- [复奏](docs/char_v3/char_4031_liesel.md)
- [贝洛内](docs/char_v3/char_4037_demetr.md)
- [露彼娜](docs/char_v3/extended_char_lu_bi_na.md)
- [沙雷](docs/char_v3/extended_char_sha_lei.md)
- [托希娅](docs/char_v3/extended_char_tuo_xi_ya.md)

### 更新 角色
- [斥罪](docs/char_v3/char_4065_judge.md)
- [伺夜](docs/char_v3/char_427_vigil.md)
- [甘比诺](docs/char_v3/extended_char_gan_bi_nuo.md)
- [卡彭](docs/char_v3/extended_char_ka_peng.md)
- [伊雷妮](docs/char_v3/extended_char_yi_lei_ni.md)
## 2026-02-11

### 新增 活动/密录
- [辞岁行](docs/stories/act49side.md)
- [奇石](docs/stories/story_ju_set_1.md)
- [终局](docs/stories/story_wang_set_1.md)
- [回家](docs/stories/story_xingzh_set_1.md)
### 新增 角色
- [望](docs/char_v3/char_2027_wang.md)
- [矩](docs/char_v3/char_4221_ju.md)
- [风絮](docs/char_v3/char_4222_taraxa.md)
- [陈昭芊](docs/char_v3/extended_char_chen_zhao_qian.md)
- [椿](docs/char_v3/extended_char_chun.md)
- [方](docs/char_v3/extended_char_fang.md)
- [后兽](docs/char_v3/extended_char_hou_shou.md)
- [颉](docs/char_v3/extended_char_jie.md)
- [均](docs/char_v3/extended_char_jun.md)
- [太尉](docs/char_v3/extended_char_tai_wei.md)
- [真龙](docs/char_v3/extended_char_zhen_long.md)
### 更新 角色
- [陈](docs/char_v3/char_010_chen.md)
- [煌](docs/char_v3/char_017_huang.md)
- [年](docs/char_v3/char_2014_nian.md)
- [夕](docs/char_v3/char_2015_dusk.md)
- [重岳](docs/char_v3/char_2024_chyue.md)
- [黍](docs/char_v3/char_2025_shu.md)
- [余](docs/char_v3/char_2026_yu.md)
- [惊蛰](docs/char_v3/char_306_leizi.md)
- [左乐](docs/char_v3/char_4121_zuole.md)
- [录武官](docs/char_v3/char_4196_reckpr.md)
- [绩](docs/char_v3/extended_char_ji.md)
- [老天师](docs/char_v3/extended_char_lao_tian_shi.md)
- [梁](docs/char_v3/extended_char_liang.md)
- [梁洵](docs/char_v3/extended_char_liang_xun.md)
- [莫佚](docs/char_v3/extended_char_mo_yi.md)
- [宁辞秋](docs/char_v3/extended_char_ning_ci_qiu.md)
- [宁述](docs/char_v3/extended_char_ning_shu.md)
- [太傅](docs/char_v3/extended_char_tai_fu.md)
- [望](docs/char_v3/char_2027_wang.md)
- [魏彦吾](docs/char_v3/extended_char_wei_yan_wu.md)
- [睚](docs/char_v3/extended_char_ya.md)
- [左宣辽](docs/char_v3/extended_char_zuo_xuan_liao.md)

====================
## 2026-01-10

### 新增 活动/密录
- [雅赛努斯复仇记](docs/stories/act48side.md)
- [像火一样燃烧](docs/stories/story_flamtl_set_1.md)(焰尾)
- [月下舞者](docs/stories/story_ray_set_2.md)(莱伊)
- [新东西](docs/stories/story_vendla_set_1.md)(刺玫)
- [最后一次探险](docs/stories/story_wulfen_set_1.md)(钼铅)
### 新增 角色
- [缇缇](docs/char_v3/char_4056_titi.md)
- [摆渡人](docs/char_v3/char_4166_varkis.md)
- [赫卡德墨](docs/char_v3/extended_char_he_ka_de_mo.md)
- [卡珊卓拉](docs/char_v3/extended_char_ka_shan_zhuo_la.md)
- [里底娅](docs/char_v3/extended_char_li_di_ya.md)
- [吕刻伊昂](docs/char_v3/extended_char_lv_ke_yi_ang.md)
- [佩里安德洛斯](docs/char_v3/extended_char_pei_li_an_de_luo_si.md)
- [西妮斯卡](docs/char_v3/extended_char_xi_ni_si_ka.md)

### 更新 活动/密录
- [反常光谱](docs/stories/main_16.md)
### 更新 角色
- [调香师](docs/char_v3/char_181_flower.md)
- [莱伊](docs/char_v3/char_4117_ray.md)
- [钼铅](docs/char_v3/char_4171_wulfen.md)
- [焰尾](docs/char_v3/char_420_flamtl.md)
- [帕拉斯](docs/char_v3/char_485_pallas.md)
- [刺玫](docs/char_v3/char_494_vendla.md)
- [米奥](docs/char_v3/extended_char_mi_ao.md)
## 2025-12-06

### 新增 活动/密录
- [未许之地](docs/stories/act47side.md)
- [沃土](docs/stories/story_demkni_set_1.md)(塞雷娅)
- [新茉莉酒馆](docs/stories/story_makiri_set_1.md)(松桐)
- [新生](docs/stories/story_philae_set_1.md)(菲莱)
- [未来的痕迹](docs/stories/story_rfalcn_set_1.md)(红隼)
### 新增 角色
- [魔王](docs/char_v3/char_4134_cetsyr.md)
- [娜斯提](docs/char_v3/char_4212_nasti.md)
- [天空盒](docs/char_v3/char_4213_skybx.md)
- [响石](docs/char_v3/char_4214_cairn.md)
- [奥克里](docs/char_v3/extended_char_ao_ke_li.md)
- [拂哀菈](docs/char_v3/extended_char_fu_ai_la.md)
- [古斯塔夫](docs/char_v3/extended_char_gu_si_ta_fu.md)
- [零五四](docs/char_v3/extended_char_ling_wu_si.md)
- [梅希亚](docs/char_v3/extended_char_mei_xi_ya.md)
- [斯凯](docs/char_v3/extended_char_si_kai.md)
- [谢尔盖](docs/char_v3/extended_char_xie_er_gai.md)
- [雅斯彭](docs/char_v3/extended_char_ya_si_peng.md)
- [伊利亚](docs/char_v3/extended_char_yi_li_ya.md)
### 更新 活动/密录
- [风暴瞭望](docs/stories/main_9.md)
### 更新 角色
- [弑君者](docs/char_v3/char_1502_crosly.md)
- [塞雷娅](docs/char_v3/char_202_demkni.md)
- [缪尔赛思](docs/char_v3/char_249_mlyss.md)
- [霍尔海雅](docs/char_v3/char_4027_heyak.md)
- [锡人](docs/char_v3/char_4151_tinman.md)
- [贾斯汀·菲茨罗伊](docs/char_v3/extended_char_5892e6.md)
- [雅拉·布克·威尔森](docs/char_v3/extended_char_d1f8dc.md)
- [斐尔迪南](docs/char_v3/extended_char_fei_er_di_nan.md)
- [杰克逊](docs/char_v3/extended_char_jie_ke_xun.md)
- [菈玛莲](docs/char_v3/extended_char_la_ma_lian.md)
- [马里亚姆](docs/char_v3/extended_char_ma_li_ya_mu.md)
## 2025-11-03
更新剧情- [雪山降临1101](docs/stories/act46side.md),
更新角色 [耶拉](docs/char_v3/char_4013_kjera.md),[缪尔赛思](docs/char_v3/char_249_mlyss.md),[赫默](docs/char_v3/char_108_silent.md)

## 2025-11-01

- [雪山降临1101](docs/stories/act46side.md), [你与时间同长](docs/stories/story_cetsyr_set_1.md)(魔王), [骑士的旅程](docs/stories/story_blkkgt_set_1.md)(锏), [谢拉格假期](docs/stories/story_halo2_set_1.md)(溯光星源), [我们都一样](docs/stories/story_lava2_set_1.md)(炎狱炎熔), [好运相伴](docs/stories/story_kichi_set_1.md)(吉星), [射向群山的最后一箭](docs/stories/story_snhunt_set_1.md)(雪猎)
- [雪猎](docs/char_v3/char_4211_snhunt.md), [银灰](docs/char_v3/char_172_svrash.md), [协律](docs/char_v3/char_4051_akkord.md), [哈蒂娅](docs/char_v3/char_394_hadiya.md), [初雪](docs/char_v3/char_174_slbell.md), [菈塔托丝·布朗陶](docs/char_v3/extended_char_0c1da6.md), [休露丝·布朗陶](docs/char_v3/extended_char_b6a906.md), [阿克托斯·佩尔罗契](docs/char_v3/extended_char_b08aae.md), [灵知](docs/char_v3/char_206_gnosis.md), [星源](docs/char_v3/char_135_halo.md), [卡罗琳](docs/char_v3/extended_char_ka_luo_lin.md), [阿德颂长老](docs/char_v3/extended_char_a_de_song_zhang_lao.md), [茱安娜](docs/char_v3/char_4211_snhunt.md), [锏](docs/char_v3/char_4116_blkkgt.md), [开斯特公爵](docs/char_v3/extended_char_kai_si_te_gong_jue.md), [哈洛德](docs/char_v3/char_4114_harold.md), [阿尔贝塔](docs/char_v3/extended_char_a_er_bei_ta.md), [尤卡坦](docs/char_v3/extended_char_you_ka_tan.md), [莫希](docs/char_v3/extended_char_mo_xi.md)

## 2025-10-10

### 更新 活动
- [反常光谱](docs/stories/main_16.md)
### 新增 角色
[阿发](docs/char_v3/extended_char_a_fa.md),[“小公爵”](docs/char_v3/extended_char_ai_li_nuo.md),[老船夫](docs/char_v3/extended_char_shen_lou.md),[马克维茨](docs/char_v3/extended_char_ma_ke_wei_ci.md),[乔万娜](docs/char_v3/extended_char_qiao_wan_na.md),[挑山人](docs/char_v3/extended_char_shang_zhong.md),[维特](docs/char_v3/extended_char_8af9ec.md),[最后的骑士](docs/char_v3/extended_char_zui_hou_de_qi_shi.md),[娜迦](docs/char_v3/extended_char_na_jia.md)
### 更新 角色
[弑君者](docs/char_v3/char_1502_crosly.md),[极境](docs/char_v3/char_401_elysm.md),[泰特斯·白杨](docs/char_v3/extended_char_8e4131.md),[博士](docs/char_v3/extended_char_bo_shi.md),[大嘴莫布](docs/char_v3/extended_char_da_zui_mo_bu.md),[发言人恰尔内](docs/char_v3/extended_char_fa_yan_ren_qia_er_nei.md),[可露希尔](docs/char_v3/char_4228_closur.md),[麦基](docs/char_v3/extended_char_mai_ji.md),[普瑞赛斯](docs/char_v3/extended_char_pu_rui_sai_si.md),[鼠王](docs/char_v3/extended_char_shu_wang.md),[瓦拉赫](docs/char_v3/extended_char_wa_la_he.md),[万尼亚大公](docs/char_v3/extended_char_wan_ni_ya_da_gong.md),[西西里夫人](docs/char_v3/extended_char_xi_xi_li_fu_ren.md)
### 删除重复角色
[科谢尼娅·涅留朵娃]实际为[冬时](docs/char_v3/char_4208_wintim.md),[别乔克]实际为[折桠](docs/char_v3/char_4207_branch.md)
## 2025-10-09 Update

### 更新 活动/密录
- [反常光谱](docs/stories/main_16.md), [无处不在](docs/stories/story_mantra_set_1.md)(真言), [谁与同行](docs/stories/story_bobb_set_1.md)(波卜), [获奖感言](docs/stories/story_tippi_set_1.md)(蒂比), [从头来过](docs/stories/story_pinecn_set_2.md)(松果)


### 新增/更新 角色

[真言](docs/char_v3/char_4204_mantra.md), [冬时](docs/char_v3/char_4208_wintim.md), [折桠](docs/char_v3/char_4207_branch.md), [阿米娅](docs/char_v3/char_002_amiya.md), [Mon3tr](docs/char_v3/char_4179_monstr.md), [Raidian](docs/char_v3/char_4195_radian.md), [阿洛伊泽·戈尔奇科娃](docs/char_v3/extended_char_292b3c.md), [叶莉萨维塔·拉齐萨拉](docs/char_v3/extended_char_e0924e.md), [科谢尼娅·涅留朵娃](docs/char_v3/char_4208_wintim.md), [雷尔金](docs/char_v3/extended_char_lei_er_jin.md), [尼克托](docs/char_v3/extended_char_ni_ke_tuo.md), [霍里](docs/char_v3/extended_char_huo_li.md), 别乔克（暂无独立展示页）, [希尔达](docs/char_v3/extended_char_xi_er_da.md), [塔露拉](docs/char_v3/char_4247_oxi.md), [九](docs/char_v3/extended_char_jiu.md), [苏利文·斯米尔诺夫](docs/char_v3/extended_char_7d359f.md), [特蕾西娅](docs/char_v3/extended_char_te_lei_xi_ya.md), [凯尔希](docs/char_v3/char_003_kalts.md), [尤里欧·布兰科·安东尼奥](docs/char_v3/extended_char_c199ba.md), [娜蒂](docs/char_v3/extended_char_na_di.md), [斯科特议员](docs/char_v3/extended_char_si_ke_te_yi_yuan.md), [蒂比](docs/char_v3/char_4191_tippi.md), [马修·托马斯](docs/char_v3/extended_char_d27430.md), [艾琳·亨特](docs/char_v3/extended_char_d65a97.md), [波卜](docs/char_v3/char_487_bobb.md), [松果](docs/char_v3/char_440_pinecn.md), [爱德森](docs/char_v3/extended_char_ai_de_sen.md), [卡夫卡](docs/char_v3/char_214_kafka.md)

## 2025-09-09 Update

### 新增 角色
- [“疤眼”](docs/char_v3/extended_char_1c8651.md)
### 更新 活动/密录
- [巴别塔](docs/stories/act33side.md),[相见欢](docs/stories/act40side.md)
### 更新 角色
- [阿斯卡纶](docs/char_v3/char_4132_ascln.md),[行箸](docs/char_v3/char_4172_xingzh.md),[厄尔苏拉](docs/char_v3/extended_char_e_er_su_la.md),[米莎](docs/char_v3/extended_char_mi_sha.md),[碎骨](docs/char_v3/extended_char_sui_gu.md),[特雷西斯](docs/char_v3/extended_char_te_lei_xi_si.md),[特蕾西娅](docs/char_v3/extended_char_te_lei_xi_ya.md),[睚](docs/char_v3/extended_char_ya.md)

## 2025-09-08 Update

新活动:
- [无忧梦呓](docs/stories/act45side.md), [跃动的微光](docs/stories/story_nymph_set_1.md)(妮芙), [只待天明](docs/stories/story_wscoot_set_1.md)(骋风), [气味游戏](docs/stories/story_whitw2_set_1.md)(荒芜拉普兰德), [决斗](docs/stories/story_ashlok_set_1.md)(灰毫)

新角色/更新角色:
- [丰川祥子](docs/char_v3/char_4182_oblvns.md), [三角初华](docs/char_v3/char_4184_dolris.md), [祐天寺若麦](docs/char_v3/char_4185_amoris.md), [若叶睦](docs/char_v3/char_4183_mortis.md), [八幡海铃](docs/char_v3/char_4186_tmoris.md), [莫菲丝](docs/char_v3/char_4152_morphs.md), [爱丽丝](docs/char_v3/char_338_iris.md), [贝娜](docs/char_v3/char_369_bena.md), [艾雅法拉](docs/char_v3/char_180_amgoat.md), [空](docs/char_v3/char_101_sora.md), [红豆](docs/char_v3/char_290_vigna.md), [可颂](docs/char_v3/char_201_moeshd.md), [妮芙](docs/char_v3/char_4146_nymph.md)

## 2025-08-02 Update

新活动:
- [墟](docs/stories/act44side.md), [迁徙前日](docs/stories/story_ctrail_set_1.md)(云迹), [日色温柔](docs/stories/story_cathy_set_1.md)(凯瑟琳), [抉择过后](docs/stories/story_hsguma_set_1.md)(星熊), [鵺切的故事](docs/stories/story_utage_set_2.md)(宴), [在人群之中](docs/stories/story_kazema_set_2.md)(风丸)
- [遥](docs/char_v3/char_4202_haruka.md), [电弧](docs/char_v3/char_4195_radian.md), [松桐](docs/char_v3/char_4199_makiri.md), [吉星](docs/char_v3/char_4203_kichi.md), [Pith](docs/char_v3/char_509_acast.md), [傀影](docs/char_v3/char_250_phatom.md), [惊蛰](docs/char_v3/char_306_leizi.md), [星熊](docs/char_v3/char_136_hsguma.md), [三船光平](docs/char_v3/extended_char_san_chuan_guang_ping.md), [铁斋](docs/char_v3/extended_char_tie_zhai.md), [惟任刑警](docs/char_v3/extended_char_wei_ren_xing_jing.md), [森内彻](docs/char_v3/char_4199_makiri.md), [哲也](docs/char_v3/extended_char_zhe_ye.md), [更纱](docs/char_v3/extended_char_geng_sha.md), [澪](docs/char_v3/extended_char_ling.md), [云迹](docs/char_v3/char_4165_ctrail.md), [凯瑟琳](docs/char_v3/char_4162_cathy.md), [克拉拉](docs/char_v3/extended_char_ke_la_la.md), [伊安](docs/char_v3/extended_char_yi_an.md), [阿森](docs/char_v3/extended_char_a_sen.md), [阿祥](docs/char_v3/extended_char_a_xiang.md), [大头](docs/char_v3/extended_char_da_tou.md), [董阿伯](docs/char_v3/extended_char_dong_a_bo.md), [鼠王](docs/char_v3/extended_char_shu_wang.md), [魏彦吾](docs/char_v3/extended_char_wei_yan_wu.md), [宴](docs/char_v3/char_337_utage.md), [绮良](docs/char_v3/char_478_kirara.md), [风丸](docs/char_v3/char_4016_kazema.md), [苦根](docs/char_v3/extended_char_ku_gen.md)


## 2025-07-08 Update

新活动:
- [镜中集](docs/stories/act19mini.md), [未必空](docs/stories/story_saga_set_1.md)(嵯峨), [夜晚荒漠上的鳞群](docs/stories/story_ray_set_1.md)(莱伊), [何须剑](docs/stories/story_reckpr_set_1.md)(录武官), [最后一案](docs/stories/story_tinman_set_1.md)(锡人)
- [乔瑟夫·格兰杰](docs/char_v3/extended_char_04c892.md), [兰可](docs/char_v3/extended_char_lan_ke.md), [小沙地兽](docs/char_v3/extended_char_xiao_sha_di_shou.md), [小玉](docs/char_v3/extended_char_xiao_yu.md), [嵯峨](docs/char_v3/char_362_saga.md), [左乐](docs/char_v3/char_4121_zuole.md), [惊蛰](docs/char_v3/char_306_leizi.md), [易](docs/char_v3/extended_char_yi.md), [李天师学徒](docs/char_v3/extended_char_li_tian_shi_xue_tu.md), [梁](docs/char_v3/extended_char_liang.md), [槐天裴](docs/char_v3/extended_char_huai_tian_pei.md), [槐琥](docs/char_v3/char_243_waaifu.md), [渡魂剑](docs/char_v3/extended_char_du_hun_jian.md), [温米](docs/char_v3/char_4081_warmy.md), [白锦](docs/char_v3/extended_char_bai_jin.md), [老天师](docs/char_v3/extended_char_lao_tian_shi.md), [老鲤](docs/char_v3/char_322_lmlee.md), [胡君](docs/char_v3/extended_char_hu_jun.md), [莫佚](docs/char_v3/extended_char_mo_yi.md), [莫斯比警探](docs/char_v3/extended_char_mo_si_bi_jing_tan.md), [莱伊](docs/char_v3/char_4117_ray.md), [蒲先生](docs/char_v3/extended_char_pu_xian_sheng.md), [郑愁](docs/char_v3/extended_char_zheng_chou.md), [重岳](docs/char_v3/char_2024_chyue.md), [锡人](docs/char_v3/char_4151_tinman.md), [阿兰娜](docs/char_v3/char_4178_alanna.md), [陈锈清](docs/char_v3/extended_char_chen_xiu_qing.md), [录武官](docs/char_v3/char_4196_reckpr.md)


## 2025-06-07 Update

新活动:
- [红丝绒](docs/stories/act43side.md), [盐漠上的海风](docs/stories/story_weedy_set_2.md)(温蒂), [何处寻宝藏](docs/stories/story_narant_set_1.md)(娜仁图亚), [不写诗的诗人](docs/stories/story_vvana_set_1.md)(薇薇安娜), [很久很久以前](docs/stories/story_christ_set_1.md)(Miss.Christine)
- [傀影](docs/char_v3/char_250_phatom.md), [莫伊拉](docs/char_v3/extended_char_mo_yi_la.md), [格蕾塔](docs/char_v3/extended_char_ge_lei_ta.md), [道尔顿](docs/char_v3/extended_char_dao_er_dun.md), [谢莉](docs/char_v3/extended_char_xie_li.md), [迈克尔](docs/char_v3/extended_char_mai_ke_er.md), [玛丽昂](docs/char_v3/extended_char_ma_li_ang.md), [蒂比](docs/char_v3/char_4191_tippi.md), [米兰妮](docs/char_v3/extended_char_mi_lan_ni.md), [斯蒂芬](docs/char_v3/extended_char_si_di_fen.md), [阿布纳](docs/char_v3/extended_char_a_bu_na.md), [Miss.Christine](docs/char_v3/char_4198_christ.md), [劳拉](docs/char_v3/extended_char_lao_la.md), [暮落](docs/char_v3/char_4025_aprot2.md), [雅拉·布克·威尔森](docs/char_v3/extended_char_d1f8dc.md), [娜仁图亚](docs/char_v3/char_4138_narant.md), [薇薇安娜](docs/char_v3/char_4098_vvana.md), [奥比娜](docs/char_v3/extended_char_ao_bi_na.md), [麦基](docs/char_v3/extended_char_mai_ji.md), [温蒂](docs/char_v3/char_400_weedy.md), [艾丽妮](docs/char_v3/char_4009_irene.md), [卡利托](docs/char_v3/extended_char_ka_li_tuo.md), [郁金香](docs/char_v3/char_513_apionr.md)
## 2025-05-30 Update

- Finished the initial 版本二角色 wiki generation (完成了版本二角色wiki的首次生成)。
- TODO(即将到来):
    - Update the index pages to hide the V1 version (更新页面， 尽量隐藏版本一)
    - Gradually fix the hallucination in 版本二 (逐渐更新修复版本二中存在的幻觉)

## Note

仍在继续建设/更新中.
- The folder `docs` are automatically generated based on the content under `data`, please do not edit. TODO: upload the script after clean up
- The folder `data/char_v3` （版本二角色） is in the middle of automatic generation, please do not edit for now;
- The folder `data/chars` (版本一角色) and `data/stories` (活动) can be manually updated/fixed.

Additional TODO items (ordered from top pri to low pri):
- Done ~~Complete the 版本二角色wiki generation~~
- Done ~~Automatically Add hyperlink between 相关活动 and 相关角色~~
- Done ~~Add character name for their indivudual stories in the story index page~~
- Selectively and gradually fix the hullcination for 版本二角色wiki and 活动wiki
- Improving the prompt and retrieval heuristics 
