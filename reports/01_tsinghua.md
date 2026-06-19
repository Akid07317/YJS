# 清华大学样本库官方资料报告

更新日期：2026-06-18

## 1. 本轮范围

本轮继续执行清华大学官方资料采集与结构化，只记录可回溯到官方页面或官方 PDF 的信息，不使用非官方结论。

已覆盖的重点院系：

- 计算机科学与技术系
- 电子工程系
- 自动化系
- 软件学院
- 清华大学深圳国际研究生院
- 交叉信息研究院
- 人工智能学院

## 2. 官方来源入口

- 清华研究生招生网：`https://yz.tsinghua.edu.cn/`
- 清华研究生招生综合信息平台：`https://yzbm.tsinghua.edu.cn/`
- 清华大学计算机科学与技术系招生信息列表：`https://www.cs.tsinghua.edu.cn/zszp/zsxx.htm`
- 清华大学深圳国际研究生院招生通知：`https://www.sigs.tsinghua.edu.cn/7941/list.htm`
- 清华大学深圳国际研究生院硕士复试栏目：`https://www.sigs.tsinghua.edu.cn/7942/list.htm`
- 清华大学交叉信息研究院研究生招生：`https://iiis.tsinghua.edu.cn/yjs/yjszs.htm`
- 清华大学人工智能学院研究生招生：`https://collegeai.tsinghua.edu.cn/xspy/yjszs.htm`
- 清华大学人工智能学院硕士统招通知列表：`https://yzbm.tsinghua.edu.cn/publish/s02/s0201/list?yxsdm=094`
- 清华大学人工智能学院推免招生通知列表：`https://yzbm.tsinghua.edu.cn/publish/s01/s0101/list?yxsdm=094`
- 清华研究生招生网公开信息页：`https://yz.tsinghua.edu.cn/xxgk/gkxx.htm`
- 清华研究生招生网硕士普通招考列表：`https://yz.tsinghua.edu.cn/zsxx/sszs/ptzk.htm`

本轮新增并已登记到 `sources_index.csv` 的核心 source_id：

- `thu_2026_cs_admissions_list`
- `thu_2026_cs_admissions_list_p2`
- `thu_2026_cs_master_retest_rules`
- `thu_2026_cs_master_retest_rules_pdf`
- `thu_2026_cs_post_admit_admin_notice`
- `thu_2026_sigs_recommendation_update`
- `thu_2026_sigs_master_root_page`
- `thu_2026_sigs_notice_public_list`
- `thu_2026_sigs_master_retest_category`
- `thu_2026_sigs_recommendation_ai`
- `thu_2026_sigs_recommendation_lmse`
- `thu_2026_sigs_recommendation_ct`
- `thu_2026_sigs_recommendation_bigdata`
- `thu_2026_iiis_admissions_list`
- `thu_2026_iiis_admissions_list_p2`
- `thu_2026_iiis_admissions_list_p3`
- `thu_2026_iiis_admissions_list_p4`
- `thu_2026_iiis_admissions_list_p5`
- `thu_2026_iiis_admissions_list_p6`
- `thu_2026_iiis_recommendation_rules`
- `thu_2026_iiis_hmt_rules`
- `thu_2026_iiis_hmt_admit_list`
- `thu_2026_ai_school_grad_admissions_page`
- `thu_2026_ai_school_doctoral_rules`
- `thu_2026_ai_school_master_notice_list`
- `thu_2026_ai_school_push_notice_list`
- `thu_2026_ai_school_notice_board`
- `thu_2026_ai_school_notice_board_p2`
- `thu_2026_ai_school_site_search_academic_exchange_day`
- `thu_2026_ai_school_site_search_summer_camp`
- `thu_2026_ai_school_site_search_zhaosheng`
- `thu_2026_ai_school_site_search_successful_closing`
- `thu_2026_ai_school_site_search_successfully_held`
- `thu_2026_ai_school_site_search_review`
- `thu_2026_ai_school_site_search_exchange_day_short`
- `thu_2026_ai_school_site_search_tuimian_exact`
- `thu_2026_ai_school_site_search_tongzhao_exact`
- `thu_2026_ai_school_site_search_master_admit_list_exact`
- `thu_2026_ai_school_site_search_retest_name_list_exact`
- `thu_2026_yz_site_search_ai_school_master_admit_list_exact`
- `thu_2026_yz_site_search_ai_school_retest_name_list_exact`
- `thu_2026_ai_school_headlines_page_p2`
- `thu_2026_ai_school_headlines_page_p3`
- `thu_2026_ai_school_news_page`
- `thu_2026_ai_school_news_page_p2`
- `thu_2026_ai_school_academic_exchange_day_notice`
- `thu_2024_ai_school_summer_camp_notice`
- `thu_2026_school_public_info`
- `thu_2026_master_regular_exam_notice_list`
- `thu_2026_master_regular_exam_notice_list_p2`
- `thu_2025_cs_master_retest_rules`
- `thu_2025_cs_master_retest_rules_pdf`
- `thu_2025_sigs_master_retest_scoreline`
- `thu_2025_sigs_master_retest_rules_list`
- `thu_2019_sigs_open_fiesta_exam_method_and_list`
- `thu_2026_yz_site_search_sigs_ai_master_admit_list_exact`
- `thu_2026_yz_site_search_sigs_ct_master_admit_list_exact`
- `thu_2026_yz_site_search_sigs_dsit_master_admit_list_exact`
- `thu_2026_yz_site_search_sigs_retest_name_list_exact`
- `thu_2026_yz_site_search_cs_master_admit_list_exact`
- `thu_2026_yz_site_search_cs_retest_name_list_exact`
- `thu_2026_yz_site_search_iiis_master_admit_list_exact`
- `thu_2026_yz_site_search_iiis_retest_name_list_exact`
- `thu_2026_iiis_site_search_master_admit_list_exact`
- `thu_2026_iiis_site_search_retest_name_list_exact`
- `thu_2026_cs_master_notice_list_yzbm`
- `thu_2026_iiis_master_notice_list_yzbm`
- `thu_2026_sigs_master_notice_list_yzbm_p1`
- `thu_2026_sigs_master_notice_list_yzbm_p2`
- `thu_2026_sigs_exam_retest_ai`
- `thu_2026_sigs_exam_retest_ct`
- `thu_2026_sigs_exam_retest_lmse`
- `thu_2026_sigs_exam_retest_bigdata`
- `thu_2026_sigs_exam_retest_dsit`

## 3. 推免资料

### 3.1 已确认

- 计算机科学与技术系已公开 `2026年硕士推免生考核及录取办法`。
  - source_id：`thu_2026_recommendation_cs_assessment`
  - 已确认环节：材料审查 资格审查 上机考试 综合面试
  - 已确认细节：材料审查至少 5 位专家评分；按招生计划 `1:1.5-1:3` 入围；综合成绩=上机 20% + 综合能力面试 5% + 专业面试 75%

- 深圳国际研究生院已公开项目级 `2026年硕士推免生考核及录取办法`。
  - `电子信息（人工智能）`
    - source_id：`thu_2026_sigs_recommendation_ai`
    - 已确认环节：材料审查 资格审查 现场面试
    - 已确认细节：至少 3 位专家审查；按 `1:1.5-1:4` 入围；`2025-08-26` 资格审查；`2025-08-27` 面试；综合成绩=面试 100%
  - `电子信息（大模型科学与工程）`
    - source_id：`thu_2026_sigs_recommendation_lmse`
    - 已确认环节：材料审查 资格审查 现场面试
    - 已确认细节：至少 3 位专家审查；按 `1:1.5-1:4` 入围；`2025-09-04` 资格审查；`2025-09-05` 面试；综合成绩=面试 100%
  - `计算机技术`
    - source_id：`thu_2026_sigs_recommendation_ct`
    - 已确认环节：材料审查 资格审查 上机考试 面试
    - 已确认细节：至少 3 位专家审查；按 `1:1.5-1:4` 入围；`2025-09-08` 资格审查与机试；`2025-09-09` 面试；综合成绩=机试 20% + 面试 80%
  - `大数据技术与工程`
    - source_id：`thu_2026_sigs_recommendation_bigdata`
    - 已确认环节：材料审查 资格审查 现场面试
    - 已确认细节：至少 3 位专家审查；按 `1:1.5-1:4` 入围；`2025-08-27` 下午资格审查；`2025-08-28` 面试；综合成绩=面试 100%

- 交叉信息研究院已公开 `2026年硕士推免生考核及录取办法`。
  - source_id：`thu_2026_iiis_recommendation_rules`
  - 已确认环节：材料审查 资格审查 笔试 面试
  - 已确认细节：至少 3 位专家审查；按 `1:1.5-1:2` 入围；`2025-08-25` 资格审查；`2025-08-26` 至 `2025-08-27` 考核；综合成绩=笔试 20% + 面试 80%

### 3.2 暂未在公开官方资料中确认

- 人工智能学院 2026 硕士推免通知与具体项目方向。
  - source_id：`thu_2026_ai_school_push_notice_list`
  - 辅助 source_id：`thu_2026_ai_school_grad_admissions_page`
  - 辅助 source_id：`thu_2026_ai_school_notice_board` 与 `thu_2026_ai_school_notice_board_p2`
  - 辅助 source_id：`thu_2026_ai_school_site_search_academic_exchange_day` `thu_2026_ai_school_site_search_summer_camp` `thu_2026_ai_school_site_search_zhaosheng` `thu_2026_ai_school_academic_exchange_day_notice`
  - 辅助 source_id：`thu_2026_ai_school_site_search_successful_registration` `thu_2026_ai_school_site_search_entry_camp` `thu_2026_ai_school_site_search_assessment` `thu_2026_ai_school_site_search_name_list`
  - 辅助 source_id：`thu_2026_ai_school_site_search_successful_closing` `thu_2026_ai_school_site_search_successfully_held` `thu_2026_ai_school_site_search_review` `thu_2026_ai_school_site_search_exchange_day_short`
  - 辅助 source_id：`thu_2026_ai_school_site_search_tuimian_exact` `thu_2026_ai_school_site_search_master_admit_list_exact`
  - 辅助 source_id：`thu_2026_yz_site_search_ai_school_master_admit_list_exact`
  - 辅助 source_id：`thu_2026_ai_school_headlines_page`
  - 辅助 source_id：`thu_2026_ai_school_headlines_page_p2` `thu_2026_ai_school_headlines_page_p3`
  - 辅助 source_id：`thu_2026_ai_school_news_page` `thu_2026_ai_school_news_page_p2`
  - 辅助 source_id：`thu_2024_ai_school_summer_camp_notice`
  - 辅助 source_id：`thu_2026_yz_site_search_ai_school`
  - 现状：`yzbm` 推免招生列表页当前仅见 `清华大学人工智能学院2026年博士生招生综合考核及录取办法`
  - 辅助 source_id：`thu_2026_ai_school_doctoral_rules`
  - 现状：学院官网研究生招生页当前仅列 `2025` 的 `接收推荐免试直博生拟录取名单公示` `招收公开招考博士研究生拟录取名单公示` 和 `2025年博士生招生综合考核及录取办法`
  - 现状：学院 `通知公告` 共 `2` 页 `8` 条，当前仅见 `2024` 讲座信息和招聘启事
  - 现状：学院 `学院头条` 共 `3` 页 `15` 条，当前仅见 `1` 条 `2026` 相关条目，即 `2026年清华大学人工智能学院大学生学术交流日通知`；第 `2` 页为 `2025` 新闻条目，第 `3` 页为 `2024` 旧条目，包括 `2024年优秀大学生夏令营圆满结束`
  - 现状：学院 `新闻动态` 共 `2` 页 `14` 条，第 `1` 页当前主要为 `2025` 新闻或公众号条目，第 `2` 页包含 `2024年优秀大学生夏令营圆满结束` 与 `清华大学成立人工智能学院` 等旧条目，未定位到 `2026` 招生回顾或结果型页面
  - 现状：学院站内搜索 `招生` 当前仅定位到 `2025` 博士招生综合考核办法 `2025` 博士拟录取公示 `2025` 直博拟录取公示与 `2024` 夏令营回顾
  - 现状：学院站内搜索 `夏令营` 当前仅定位到 `2024年优秀大学生夏令营` 与 `2024年优秀大学生夏令营圆满结束`
  - 现状：学院站内搜索 `学术交流日` 可定位到 `2026年清华大学人工智能学院大学生学术交流日通知`，正文明确 `2026-05-15` 至 `2026-05-17` 活动时间与 `2026-04-22` 至 `2026-04-30 17:00` 报名时段，但未明示为 `2026` 硕士推免考核或录取办法
  - 现状：学院站内搜索 `报名成功` 仅回指上述 `2026` 学术交流日通知，未定位到单独的入选 结果反馈或后续考核页面
  - 现状：学院站内搜索 `入营` 当前仅定位到 `2024` 夏令营圆满结束页面，未定位到 `2026` 学术交流日后续页面
  - 现状：学院站内搜索 `考核` 与 `名单` 当前仅定位到 `2025` 博士生综合考核办法 `2025` 公开招考博士拟录取名单公示和 `2025` 接收推荐免试直博生拟录取名单公示，未定位到 `2026` 硕士推免考核办法或名单页
  - 现状：学院站内搜索 `圆满结束` 与 `成功举办` 当前返回同一组结果，主要是 `清华大学人工智能学院2024年优秀大学生夏令营圆满结束` `2024年优秀大学生夏令营` 和 `2025` 博士类条目，未定位到 `2026` 学术交流日后续结果页
  - 现状：学院站内搜索 `回顾` 与 `交流日` 当前返回同一组结果，主要是 `2024年优秀大学生夏令营` 与 `清华大学2025年人工智能学院接收推荐免试直博生拟录取名单公示` 等条目，未定位到 `2026` 学术交流日回顾或结果页
  - 现状：学院站内精确检索 `推免` 当前返回结果较杂，包含 `2026年清华大学人工智能学院大学生学术交流日通知` 及人物 实验室页面，但未定位到明确的 `2026` 硕士推免规则或名单页
  - 现状：学院站内精确检索 `硕士拟录取名单` 当前返回无结果页，未定位到 `2026` 硕士推免拟录取名单页面
  - 现状：学校研招网站内精确检索 `人工智能学院 硕士拟录取名单` 当前返回学校研招站通用搜索落地页，显示培养项目与招生宣传类入口，未显示目标名单结果
  - 现状：`thu_2024_ai_school_summer_camp_notice` 正文明确 `2024年优秀大学生夏令营` 是研究生人才选拔的重要组成部分，但正文主体写的是 `清华大学交叉信息研究院`，不能直接外推为 `2026` 人工智能学院推免规则
  - 现状：学校研招网站内检索 `人工智能学院` 当前仅见 `2026年本科学历国际学生攻读博士学位申请指南` 与院系信息入口
  - 当前结论：`Not found in public official sources yet.`

## 4. 统招目录与计划

### 4.1 已确认的方向级计划

- 计算机科学与技术系
  - `085400 电子信息 - 01（全日制）计算机科学与技术专业硕士`
  - 计划：13
  - 科目：`101/201/301/826`
  - source_id：`thu_2026_master_catalog_cs`

- 电子工程系
  - `085400 电子信息 - 01（全日制）电子与通信工程`
  - 计划：33
  - 科目：`101/201/301/830`
  - source_id：`thu_2026_master_catalog_ee`

- 自动化系
  - `085400 电子信息 - 01（全日制）控制与智能`
  - 计划：7
  - 科目：`101/201/301/827`
  - source_id：`thu_2026_master_catalog_automation`
  - `085400 电子信息 - 02（全日制）大数据工程`
  - 计划：14
  - 科目：`101/201/301/827`
  - source_id：`thu_2026_master_catalog_automation`
  - 备注：公开说明第二学期在贵州实践

- 软件学院
  - `085405 软件工程 - 01（全日制）智能软件工程`
  - 计划：10
  - 科目：`101/201/301/824`
  - source_id：`thu_2026_master_catalog_software`

- 深圳国际研究生院
  - `0812J3 数据科学和信息技术 - 01（全日制）数据科学交叉学科`
  - 计划：30
  - 科目：`101/201/301/843`
  - source_id：`thu_2026_master_catalog_sigs`
  - `085400 电子信息 - 03（全日制）人工智能`
  - 计划：30
  - 科目：`101/201/301/827`
  - source_id：`thu_2026_master_catalog_sigs`
  - `085400 电子信息 - 11（全日制）大模型科学与工程`
  - 计划：14
  - 科目：`101/201/301/826`
  - source_id：`thu_2026_master_catalog_sigs`
  - `085404 计算机技术 - 01（全日制）计算机技术`
  - 计划：21
  - 科目：`101/201/301/826`
  - source_id：`thu_2026_master_catalog_sigs`
  - `085411 大数据技术与工程 - 01（全日制）大数据技术与工程项目`
  - 计划：16
  - 科目：`101/201/301/827`
  - source_id：`thu_2026_master_catalog_sigs`

### 4.2 结构性信息

- 深圳国际研究生院 `085400 电子信息` 专业总计划为 `180`。
  - 本轮已确认其中与本项目强相关的公开方向包括人工智能 大模型科学与工程
  - source_id：`thu_2026_master_catalog_sigs`

- 自动化系 `085400 电子信息` 专业总计划为 `21`。
  - 本轮确认拆分为控制与智能 `7` 和大数据工程 `14`
  - source_id：`thu_2026_master_catalog_automation`

- 人工智能学院未在学校层面 `2026年硕士研究生招生专业目录_统招(含招生人数)` 中找到 `094` 对应的硕士专业条目。
  - source_id：`thu_2026_ai_school_grad_admissions_page`
  - 补充：学院官网研究生招生入口当前也未显示 `2026` 硕士统招条目
  - 补充 source_id：`thu_2026_ai_school_notice_board` 与 `thu_2026_ai_school_notice_board_p2` 当前也未显示 `2025` 或 `2026` 招生通知
  - 补充 source_id：`thu_2026_ai_school_site_search_tongzhao_exact` `thu_2026_ai_school_site_search_retest_name_list_exact` `thu_2026_ai_school_site_search_master_admit_list_exact` 当前均未显示 `2026` 硕士统招通知或名单页
  - 补充 source_id：`thu_2026_yz_site_search_ai_school_retest_name_list_exact` `thu_2026_yz_site_search_ai_school_master_admit_list_exact` 当前也均未显示 `2026` 人工智能学院硕士名单页
  - 当前结论：`Not found in public official sources yet.`

## 5. 复试资料

### 5.1 已确认

- 清华大学已公开学校层面的 `2026年硕士生招生复试基本分数线`。
  - source_id：`thu_2026_master_retest_scoreline`
  - 重要限制：该 PDF 是学校层面学科或专业学位类别线 不能直接等同院系方向线

- 清华大学已公开学校层面的 `2026年硕士研究生招生复试录取办法`。
  - source_id：`thu_2026_master_retest_rules`
  - 已确认内容：复试方式以院系和方向公布口径为准

- 计算机科学与技术系已公开院系级 `2026年硕士统招生复试录取实施细则`。
  - source_id：`thu_2026_cs_master_retest_rules_pdf`
  - 已确认分数线：`085400 电子信息 - 01计算机科学与技术专业硕士` 入围线为 `总分332 政治57 外语57 业务课一104 业务课二70`
  - 已确认总成绩算法：`总成绩=初试500分*1 + 机考100分*1 + 面试100分*4`
  - 已确认排序规则：同分依次比较面试 机试 826 301 101 201
  - 已确认安排：`2026-03-23` 资格审查与上机考试；`2026-03-25` 面试暂定

- 深圳国际研究生院已在 `yzbm` 院系通知列表公开多项 `2026年硕士统招生复试录取实施细则`。
  - `电子信息（人工智能）`
    - source_id：`thu_2026_sigs_exam_retest_ai`
    - 入围线：`总分330 政治55 外语60 业务课一95 业务课二85`
    - 复试：笔试在面试中进行 + 现场面试
    - 总成绩：`初试500 + 复试笔试100*0.5 + 复试面试100*4.5`
    - 时间：`2026-03-24` 资格审查；`2026-03-25` 面试
  - `电子信息（大模型科学与工程）`
    - source_id：`thu_2026_sigs_exam_retest_lmse`
    - 入围线：`总分330 政治55 外语55 业务课一110 业务课二70`
    - 复试：笔试在面试中进行 + 现场面试
    - 总成绩：`初试500 + 复试笔试100*0.5 + 面试100*4.5`
    - 时间：`2026-03-26` 资格审查；`2026-03-27` 面试
  - `计算机技术`
    - source_id：`thu_2026_sigs_exam_retest_ct`
    - 入围线：`总分330 政治50 外语50 业务课一80 业务课二70`
    - 复试：上机笔试 + 面试
    - 总成绩：`初试500 + 复试笔试100*1 + 复试面试100*4`
    - 时间：`2026-03-23` 资格审查与机试；`2026-03-24` 面试
  - `大数据技术与工程`
    - source_id：`thu_2026_sigs_exam_retest_bigdata`
    - 入围线：`总分330 政治50 外语50 业务课一90 业务课二75`
    - 复试：笔试在面试中进行 + 现场面试
    - 总成绩：`初试500 + 复试笔试100*0.5 + 面试100*4.5`
    - 时间：`2026-03-25` 资格审查；`2026-03-26` 面试
  - `数据科学和信息技术`
    - source_id：`thu_2026_sigs_exam_retest_dsit`
    - 入围线：`总分340 政治50 外语50 业务课一80 业务课二70`
    - 复试：英文文献笔试 + 全英文面试
    - 总成绩：`初试500 + 复试笔试100*1 + 面试100*4`
    - 时间：`2026-03-28` 资格审查；`2026-03-29` 面试

### 5.2 暂未在公开官方资料中确认

- 计算机科学与技术系 `2026` 硕士复试名单与硕士拟录取名单公示。
  - `thu_2026_cs_admissions_list` 与 `thu_2026_cs_master_notice_list_yzbm` 当前仅见复试细则和后续事项说明
  - `thu_2026_cs_admissions_list` 所在官方列表共 `11` 条且仅 `2` 页
  - `thu_2026_cs_admissions_list_p2` 当前已回退到 `2025` 博士类条目
  - `thu_2026_cs_site_search_master_admit_list_exact` 与 `thu_2026_cs_site_search_retest_name_list_exact` 的院系站内搜索结果主要为委员会名单和 `2019-2020` 博士生相关新闻 未定位到 `2026` 硕士复试名单或拟录取名单页面
  - `thu_2026_yz_site_search_cs_master_admit_list_exact` 与 `thu_2026_yz_site_search_cs_retest_name_list_exact` 在学校研招网站内精确检索 `计算机科学与技术系 硕士拟录取名单` 与 `计算机科学与技术系 复试名单` 后 当前均返回学校研招站通用搜索落地页，未显示目标名单结果
  - 当前结论：`Not found in public official sources yet.`

- 深圳国际研究生院相关方向 `2026` 硕士统招拟录取名单。
  - `thu_2026_sigs_master_root_page` 已确认学院站硕士招生主入口下的主要官方子栏目为 `招生简章` `通知公示` `硕士复试` `夏令营`
  - `thu_2026_sigs_master_notice_list_yzbm_p1` 与 `thu_2026_sigs_master_notice_list_yzbm_p2` 已公开多项复试实施细则
  - `thu_2026_sigs_notice_public_list` 当前可见 `2026` 专业课考试大纲 初试科目拟调整 推免持续更新和咨询方式
  - `thu_2026_sigs_notice_public_list` 所在官方栏目共 `4` 页
  - `thu_2026_sigs_notice_public_list_p2` 至 `p4` 已回退到 `2019-2024` 旧通知
  - `thu_2026_sigs_master_retest_category` 当前页面仍主要显示 `2025` 及更早条目
  - `thu_2026_sigs_master_retest_category` 所在官方栏目共 `7` 页
  - `thu_2026_sigs_master_retest_category_p2` 至 `p7` 已回退到 `2022-2024` 复试实施细则与分数线
  - `thu_2026_yz_site_search_sigs` 显示学校研招网站内检索 `深圳国际研究生院` 当前仅见国际项目和学校层面招生简章等结果
  - `thu_2026_yz_site_search_sigs_ai_master_admit_list_exact` `thu_2026_yz_site_search_sigs_ct_master_admit_list_exact` `thu_2026_yz_site_search_sigs_dsit_master_admit_list_exact` 与 `thu_2026_yz_site_search_sigs_retest_name_list_exact` 在学校研招网站内精确检索相关项目拟录取名单与复试名单后 当前均返回学校研招站通用搜索落地页，未显示目标名单结果
  - `thu_2026_yz_site_search_sigs_lmse_master_admit_list_exact` `thu_2026_yz_site_search_sigs_lmse_retest_name_list_exact` `thu_2026_yz_site_search_sigs_bigdata_master_admit_list_exact` `thu_2026_yz_site_search_sigs_bigdata_retest_name_list_exact` `thu_2026_yz_site_search_sigs_ei_ai_master_admit_list_exact` 与 `thu_2026_yz_site_search_sigs_ei_ai_retest_name_list_exact` 也均回退到相同的学校研招站通用搜索落地页，仅显示 `联合培养双授联授学位项目` `专业学位项目` `全英文学位项目` 与招生宣传入口，未呈现目标名单条目
  - 已补 `2025` 跨年样本 `thu_2025_sigs_master_retest_scoreline` 与 `thu_2025_sigs_master_retest_rules_list` 可见学院站当年公开的是分数线页和复试实施细则汇总页
  - 已补 `2019` 历史样本 `thu_2019_sigs_open_fiesta_exam_method_and_list` 其正文含 `Open FIESTA统招复试名单公示.pdf`
  - 对 SIGS 官方搜索接口复测时 `https` 请求返回 `SSL_ERROR_SYSCALL`，`http` 请求返回 `Empty reply from server`，该接口暂不能作为稳定复现入口
  - 当前结论：`Not found in public official sources yet.`

- 交叉信息研究院 `2026` 硕士统招复试实施细则与拟录取名单。
  - `thu_2026_iiis_admissions_list` 当前可见 `2026` 硕士推免通知与港澳台通知
  - `thu_2026_iiis_admissions_list_p2` 至 `p6` 已回退到 `2024-2010` 旧条目
  - `thu_2026_iiis_hmt_rules` 与 `thu_2026_iiis_hmt_admit_list` 已确认公开的是港澳台招生规则和港澳台拟录取名单
  - `thu_2026_iiis_master_notice_list_yzbm` 当前为“暂无数据”
  - `thu_2026_iiis_site_search_tongzhao` 经表单重放后保留查询词 `统招`，当前仅显示 `2011级研究生招生公告` 等旧条目
  - `thu_2026_iiis_site_search_master_admit_list_exact` 与 `thu_2026_iiis_site_search_retest_name_list_exact` 经表单重放后当前仅见 `2026年招收港澳台地区研究生拟录取名单公示` 等条目，未定位到 `2026` 大陆硕士统招复试或拟录取页面
  - `thu_2026_yz_site_search_iiis_master_admit_list_exact` 与 `thu_2026_yz_site_search_iiis_retest_name_list_exact` 在学校研招网站内精确检索 `交叉信息研究院 硕士拟录取名单` 与 `交叉信息研究院 复试名单` 后 当前也均返回学校研招站通用搜索落地页，未显示目标名单结果
  - 当前结论：`Not found in public official sources yet.`

- 人工智能学院 `2026` 硕士统招通知与名单页。
  - `thu_2026_ai_school_master_notice_list` 当前为“暂无数据”
  - 学校层面 `2026` 统招目录总页未见 `094` 人工智能学院硕士专业条目
  - `thu_2026_ai_school_grad_admissions_page` 当前仅列 `2025` 直博与博士条目
  - `thu_2026_ai_school_notice_board` 与 `thu_2026_ai_school_notice_board_p2` 当前仅见 `2024` 讲座与招聘信息
  - `thu_2026_ai_school_site_search_tongzhao_exact` 经表单重放后当前返回无结果页
  - `thu_2026_ai_school_site_search_retest_name_list_exact` 与 `thu_2026_ai_school_site_search_master_admit_list_exact` 经表单重放后当前均返回无结果页 未定位到 `2026` 硕士复试名单或拟录取名单页面
  - `thu_2026_yz_site_search_ai_school_retest_name_list_exact` 与 `thu_2026_yz_site_search_ai_school_master_admit_list_exact` 在学校研招网站内精确检索 `人工智能学院 复试名单` 与 `人工智能学院 硕士拟录取名单` 后当前也均返回学校研招站通用搜索落地页，显示培养项目与招生宣传类入口，未显示目标名单结果
  - 当前结论：`Not found in public official sources yet.`

- 学校层面 `2026` 硕士统招拟录取名单。
  - `thu_2026_school_public_info` 当前仅见 `2026` 公开招考博士拟录取名单公示
  - `thu_2026_master_regular_exam_notice_list` 当前仅见 `2026` 硕士复试基本分数线与复试录取办法
  - `thu_2026_master_regular_exam_notice_list` 所在官方列表共 `17` 条且仅 `2` 页
  - `thu_2026_master_regular_exam_notice_list_p2` 当前已回退到 `2024-2025` 旧通知
  - `thu_2026_yz_site_search_master_admit_list_exact` 与 `thu_2026_yz_site_search_retest_name_list_exact` 使用已核对的学校总站官方搜索表单参数后 仍只返回港澳台拟录取名单说明与学校层面复试规则 未定位到 `2026` 大陆硕士统招名单或复试名单页面
  - `thu_2024_school_public_info_admit_expiry_notice` 说明学校公开信息页至少对 `2024` 的推免直硕 直博与部分博士拟录取名单采用“公示期满后仅留说明页”的展示方式 这提示当前名单类页面存在可见性风险 但不能据此反推 `2026` 硕士统招名单一定已发布
  - 当前结论：`Not found in public official sources yet.`

## 6. 跨年样本补充

- 计算机科学与技术系 `2025` 硕士统招生复试录取实施细则已补充入库。
  - source_id：`thu_2025_cs_master_retest_rules_pdf`
  - 已确认分数线：`081200 计算机科学与技术` 入围线为 `总分343 政治55 外语60 业务课一110 业务课二90`
  - 已确认总成绩算法：`总成绩=初试500分*1 + 机考100分*1 + 面试100分*4`
  - 已确认安排：`2025-03-24` 资格审查与机试；`2025-03-25` 面试暂定
  - 已确认补充：`2025年将计算机科学与技术专业（代码0812）招生计划调整为13个`

- 深圳国际研究生院 `2025` 硕士统招分数线页与复试实施细则汇总页已补充入库。
  - source_id：`thu_2025_sigs_master_retest_scoreline`
  - source_id：`thu_2025_sigs_master_retest_rules_list`
  - 已确认内容：`2025` 学院站直接公开了硕士研究生考生入围复试分数线页面
  - 已确认内容：`2025` 学院站另有 `硕士统招生复试录取实施细则（持续更新）` 汇总页 其正文为项目级 PDF 列表
  - 风险提示：当前可见 `2025` 汇总页未显示名单型附件 不能据此推断 `2026` 一定不会单独公示名单

- 深圳国际研究生院 `2019` Open FIESTA 统考录取工作办法及名单样本已补充入库。
  - source_id：`thu_2019_sigs_open_fiesta_exam_method_and_list`
  - 已确认内容：正文直接挂出 `Open FIESTA复试录取工作办法.pdf` 与 `Open FIESTA统招复试名单公示.pdf`
  - 风险提示：该页仅用于历史发布方式对照 不能直接外推 `2026` 的公开口径

- 人工智能学院域名下的 `2024年优秀大学生夏令营` 官方页已补充入库。
  - source_id：`thu_2024_ai_school_summer_camp_notice`
  - 重要边界：该页正文主体写的是 `清华大学交叉信息研究院`
  - 已确认内容：正文明确写有 `优秀大学生夏令营是我院研究生人才选拔的重要组成部分`
  - 已确认内容：活动时间为 `2024-05-25` 至 `2024-05-26` 和 `2024-06-01` 至 `2024-06-02`
  - 已确认内容：面向 `优秀本科三年级在校生`
  - 风险提示：该页不能直接等同为 `2026` 人工智能学院推免通知，只能作为跨年对照样本

## 7. 导师与实验室入口

本轮仍以招生资料为主，导师与实验室只确认官方入口，尚未写入 `tutor_lab_master.csv`：

- 计算机科学与技术系主页：`https://www.cs.tsinghua.edu.cn/`
- 交叉信息研究院主页：`https://iiis.tsinghua.edu.cn/`
- 深圳国际研究生院主页：`https://www.sigs.tsinghua.edu.cn/`

## 8. 已确认事实

- 清华计算机系 `2026` 统招公开目录明确列出 `085400 电子信息-01计算机科学与技术专业硕士`，计划 `13`。
- 清华计算机系 `2026` 统招复试实施细则已公开，并给出院系级入围线 总成绩算法 排序规则与时间安排。
- 清华 SIGS `2026` 推免项目级 PDF 已公开覆盖 `人工智能` `大模型科学与工程` `计算机技术` `大数据技术与工程`。
- 清华 SIGS `2026` 统招复试实施细则已在 `yzbm` 院系通知页公开覆盖 `人工智能` `大模型科学与工程` `计算机技术` `大数据技术与工程` `数据科学和信息技术`。
- 清华 SIGS 硕士招生总入口当前显示的主要官方子栏目为 `招生简章` `通知公示` `硕士复试` `夏令营`，未见单独的录取结果栏目。
- 清华 SIGS 学院站 `7941` 通知公示页当前公开了 `2026` 大纲 初试科目拟调整 推免更新和咨询方式，但未显示 `2026` 硕士统招拟录取名单。
- 清华 SIGS 学院站 `7941` 栏目当前共 `4` 页，`7942` 栏目当前共 `7` 页，已翻查全部分页。
- 清华 SIGS 学院站 `7941` 的第 `2-4` 页和 `7942` 的第 `2-7` 页已回退到 `2019-2024` 旧通知或 `2022-2024` 复试条目，未发现隐藏的 `2026` 名单类页面。
- 清华 SIGS 的跨年官方样本显示 `2025` 学院站公开的是 `分数线页 + 复试实施细则汇总页` 而 `2019` 曾公开 `录取工作办法及名单` 页面并挂出 `统招复试名单公示.pdf`。
- 清华 IIIS `2026` 推免考核办法已公开，并明确存在笔试与面试两个环节。
- 清华 IIIS `2026` 已公开港澳台综合考核办法和港澳台拟录取名单，但这不能替代大陆硕士统招复试或拟录取证据。
- 清华 IIIS 官方 `研究生招生` 列表第 `2-6` 页已回退到 `2024-2010` 旧条目，未发现隐藏的 `2026` 大陆硕士统招名单类页面。
- 清华 IIIS 官方站内搜索 `统招` 经精确表单重放后当前仍仅返回 `2011级研究生招生公告` 等旧条目，未显示 `2026` 大陆硕士统招复试或拟录取页面。
- 清华 IIIS 官方站内搜索 `硕士拟录取名单` 与 `复试名单` 经精确表单重放后返回同一结果状态，其唯一相关招生条目是 `2026年招收港澳台地区研究生拟录取名单公示`，未显示 `2026` 大陆硕士统招名单页。
- 清华人工智能学院官网 `研究生招生` 页当前仅列 `2025` 的直博与博士条目，共 `3` 条，未显示 `2026` 硕士推免或硕士统招通知。
- 清华人工智能学院 `通知公告` 栏当前共 `2` 页 `8` 条，页面内容停在 `2024-07-12` 至 `2024-12-18` 的讲座与招聘信息，未发现 `2025` 或 `2026` 招生通知。
- 清华人工智能学院 `学院头条` 当前共 `15` 条，当前页仅见 `1` 条 `2026` 相关条目，即 `2026年清华大学人工智能学院大学生学术交流日通知`，未见其后续回顾或结果型页面。
- 清华人工智能学院 `学院头条` 第 `2` 页当前为 `2025` 新闻条目，第 `3` 页当前仅见 `2024` 旧条目，包括 `2024年优秀大学生夏令营圆满结束`，仍未见 `2026` 学术交流日后续页面。
- 清华人工智能学院 `新闻动态` 共 `2` 页 `14` 条，第 `1` 页当前主要为 `2025` 新闻或公众号条目，第 `2` 页包含 `2024` 夏令营圆满结束与学院成立等旧条目，未见 `2026` 招生回顾或结果型页面。
- 清华人工智能学院两个官方入口当前不同步：`yzbm` 已显示 `2026年博士生招生综合考核及录取办法`，但学院官网 `研究生招生` 页仍只显示 `2025` 的直博与博士条目。
- 清华人工智能学院官方站内搜索 `学术交流日` 已定位到 `2026年清华大学人工智能学院大学生学术交流日通知`；该页明确活动时间 报名时段和材料要求，但未明示其属于 `2026` 硕士推免或统招招生规则。
- 清华人工智能学院官方站内搜索 `招生` 当前仅返回 `2025` 博士类条目和 `2024` 夏令营回顾，仍未定位到明确的 `2026` 硕士推免或统招通知。
- 清华人工智能学院官方站内搜索 `夏令营` 当前仅返回 `2024` 夏令营通知和 `2024` 夏令营圆满结束，未定位到 `2026` 夏令营或推免通知。
- 清华人工智能学院官方站内搜索 `报名成功` 当前仅返回 `2026` 学术交流日通知，未显示单独的入选或后续考核结果页面。
- 清华人工智能学院官方站内搜索 `入营` 当前仅返回 `2024` 夏令营圆满结束页面，未显示 `2026` 学术交流日后续页面。
- 清华人工智能学院官方站内搜索 `考核` 与 `名单` 当前仅返回 `2025` 博士综合考核办法以及 `2025` 博士或直博拟录取公示，未显示 `2026` 硕士推免或统招名单页。
- 清华人工智能学院官方站内搜索 `圆满结束` 与 `成功举办` 当前返回同一组结果，主要是 `2024` 夏令营圆满结束 `2024` 夏令营通知及 `2025` 博士类条目，未显示 `2026` 学术交流日后续结果页。
- 清华人工智能学院官方站内搜索 `回顾` 与 `交流日` 当前返回同一组结果，主要是 `2024` 夏令营通知与 `2025` 直博拟录取公示等条目，未显示 `2026` 学术交流日回顾或结果页。
- 清华人工智能学院官方站内精确检索 `推免` 当前返回结果较杂，包含 `2026` 学术交流日通知及人物 实验室页面，但未显示明确的 `2026` 硕士推免规则或名单页。
- 清华人工智能学院官方站内精确检索 `统招` 当前返回无结果页。
- 清华人工智能学院官方站内精确检索 `硕士拟录取名单` 与 `复试名单` 当前均返回无结果页，未显示 `2026` 硕士名单页面。
- 清华研究生招生网站内精确检索 `人工智能学院 硕士拟录取名单` 与 `人工智能学院 复试名单` 当前均返回学校研招站通用搜索落地页，显示培养项目与招生宣传类入口，未呈现目标名单条目。
- 清华研究生招生网站内检索 `人工智能学院` 当前仅返回 `2026` 国际博士申请指南和院系信息入口，未显示 `2026` 硕士推免或统招名单页。
- 清华研究生招生网站内检索 `深圳国际研究生院` 当前仅返回国际项目和学校层面招生简章等结果，未显示 `2026` 常规硕士拟录取名单页。
- 清华研究生招生网站内精确检索 `深圳国际研究生院 人工智能 拟录取名单` `深圳国际研究生院 计算机技术 拟录取名单` `深圳国际研究生院 数据科学和信息技术 拟录取名单` 与 `深圳国际研究生院 复试名单` 当前均回退到学校研招站通用搜索落地页，未呈现目标名单条目。
- 清华研究生招生网站内继续精确检索 `深圳国际研究生院 大模型科学与工程 拟录取名单` `深圳国际研究生院 大模型科学与工程 复试名单` `深圳国际研究生院 大数据技术与工程 拟录取名单` `深圳国际研究生院 大数据技术与工程 复试名单` 以及 `深圳国际研究生院 电子信息 人工智能 拟录取名单` `深圳国际研究生院 电子信息 人工智能 复试名单`，当前也均回退到同一通用搜索落地页，仅显示培养项目与招生宣传类入口。
- 清华计算机系按 URL 可追溯的院系站内搜索检索 `硕士拟录取名单` 与 `复试名单`，返回结果主要是委员会名单和 `2019-2020` 博士生相关新闻，未显示 `2026` 硕士名单页。
- 清华研究生招生网站内精确检索 `计算机科学与技术系 硕士拟录取名单` 与 `计算机科学与技术系 复试名单` 当前均返回学校研招站通用搜索落地页，未呈现目标名单条目。
- 清华 IIIS `2026` 的 `yzbm` 硕士统招通知列表页当前为“暂无数据”。
- 清华研究生招生网站内精确检索 `交叉信息研究院 硕士拟录取名单` 与 `交叉信息研究院 复试名单` 当前均返回学校研招站通用搜索落地页，未呈现目标名单条目。
- 清华研究生招生网学校层面公开信息页与硕士普通招考页当前都未显示 `2026` 硕士统招拟录取名单。
- 清华计算机系 `2025` 统招复试实施细则已公开，可作为跨年样本。
- 清华软件学院 `2026` 统招公开目录明确列出 `085405 软件工程-智能软件工程`，计划 `10`。
- 清华自动化系 `2026` 统招公开目录明确列出 `控制与智能` 和 `大数据工程` 两个电子信息方向。

## 9. 不确定点与风险

- 人工智能学院推免列表页目前只见博士通知，不能据此推断其一定不招收硕士推免。
- 人工智能学院统招通知列表页返回“暂无数据”，不能据此推断其一定没有后续硕士通知。
- 人工智能学院官网研究生招生页当前只见旧的直博与博士条目，不能据此推断学院一定不招收 `2026` 硕士。
- 交叉信息研究院港澳台拟录取名单属于不同招生类别，不能混作大陆硕士统招拟录取名单。
- 学校层面复试线不能下沉解释为院系具体方向线。
- 学校公开信息页存在 `拟录取名单公示期满说明`，说明至少部分名单类公示在期满后可能不再继续展示原名单；这会影响当前可见性，但不能据此倒推出某个 `2026` 硕士统招名单一定发过。
- 学校总站按已核对的官方搜索表单参数检索 `硕士拟录取名单` 与 `复试名单`，结果仍只见港澳台拟录取说明和学校层面复试规则；这可以说明当前公开搜索可见性有限，但不能单独证明从未发布过大陆硕士名单页。
- SIGS 学院站历史发布形态并不稳定：`2019` 曾含名单型附件 而 `2025` 当前可见样本仅见分数线页和复试实施细则汇总页 因此不能把任一年份的公开方式直接外推到 `2026`。
- 目前公开资料仍未定位到 `CS` `SIGS` `IIIS` 的 `2026` 硕士统招拟录取名单，因此录取结果统计仍不可填写。
- 导师与实验室结构化尚未开始，`tutor_lab_master.csv` 目前仅保留表头。

## 10. 下一步建议任务

- 优先继续跟踪 `CS / SIGS / IIIS / 人工智能学院` 的 `2026` 拟录取名单与后续公示。
- 对 `SIGS` 优先盯 `yzbm` 院系通知页而不是只盯学院站 `7942` 栏目，重点跟踪 `人工智能 计算机技术 大模型科学与工程 大数据技术与工程 数据科学和信息技术`。
- 对 `人工智能学院` 应继续以 `研招综合平台列表页 + 学院官网官方通知` 双线核查，不用第三方帖子补空缺。
- 若继续扩展跨年样本，建议下一步补 `2024 SIGS 计算机技术项目` 复试细则，再补 `2023 SIGS` 分数线或复试办法页。
- 进入导师阶段时，再从 `cs.tsinghua.edu.cn` `iiis.tsinghua.edu.cn` `sigs.tsinghua.edu.cn` 的官方师资与实验室入口开始采集。
