# Project Overview

## 概要

JSTQB/ISTQB Generic Test Process を AI で支援する MCP サーバー。Generic Test Process 全7工程（Test Planning 〜 Test Completion）のテスト成果物の作成・レビュー・分析を段階的に提供する構想のうち、**Phase 1（Test Planning）・Phase 2（Test Analysis）・Phase 3（Test Design）・Phase 5（実務適用）を完了**し、現在 tool 31本 / resource 41 URI / prompt 12本を実装済み。残るフェーズは Phase 4（Test Monitoring and Control / Test Implementation / Test Execution / Test Completion への拡張）で未計画（着手時に再計画）。どのツールがどのフェーズに属し何を検査するかは [`docs/roadmap.md`](../roadmap.md) のフェーズ計画表が一次情報であり、本書は構成・コマンド・拡張パターンのみを扱う。設計の柱は2つ: (1) 思考を強制するフレームを resource として与える、(2) 埋めたつもりで埋まっていないこと（空セル・裏付けのない網羅宣言・実在しない引用・どのコンテナにも属さない条件）を暴く決定的検査を純関数で実装する。各ツールは「機械的チェック（純関数・vitestで単体テスト）」と「意味的レビュー（チェックリストを出力し呼び出し側LLMが適用）」の二層構成を取り、検査が実行できなかった場合は合格ではなく「検査不能（要確認）」として出力する。JSTQBの知識はパラフレーズした構造化データとして resource に保持する（独立した汎用知識ベースにはしない）。

## 技術スタック

- TypeScript（ESM、`NodeNext` module/moduleResolution）
- `@modelcontextprotocol/sdk`（`McpServer` + `StdioServerTransport`）
- `zod`（tool入力スキーマ）
- `vitest`（単体テスト）

## コマンド

```bash
npm install       # 依存関係インストール
npm run build     # tsc でコンパイル -> dist/
npm run dev       # tsc --watch
npm start         # node dist/server.js を起動（stdio transport）
npm test          # vitest run
npm run inspect   # build後、MCP Inspectorで動作確認
```

## ディレクトリ構成

```text
src/
  server.ts            # McpServer作成・resource/tool/prompt登録・stdio接続
  types.ts             # 共有型（TestPlanInput, TestPlanTemplate, JstqbGlossary 等）
  resources/
    index.ts                    # 全resourceを登録
    testPlanTemplate.ts         # テスト計画テンプレート（JSTQB準拠15章構造＋固定ボイラープレート）
    jstqbGlossary.ts            # JSTQB用語のパラフレーズ集（jstqb://glossary/core）
    testPlanReviewChecklist.ts  # テスト計画書レビューチェックリスト（testplan://review/checklist）
    ambiguityLexicon.ts         # テスト計画書レビュー用曖昧語レキシコン（testplan://review/ambiguity-lexicon）
    testBasisReviewChecklist.ts # テストベースレビューチェックリスト（testbasis://review/checklist）
    testPerspectiveCatalog.ts   # テスト観点カタログ18カテゴリ（testcondition://perspectives/catalog）＋技法ID→ツール名の対応表
    guidewordDictionary.ts      # ガイドワード辞書（testcondition://guidewords/dictionary）
    riskAnalysisFrame.ts        # リスク分析フレーム（testcondition://risk/frame）
    testTechniqueCatalog.ts     # テスト技法カタログ＋技法選定決定表（testdesign://techniques/catalog）
    testSpecificationReviewChecklist.ts # テスト仕様書レビューチェックリスト14項目（testspec://review/checklist）
    idPopulationAuditCriteria.ts # ID母集団監査の判定区分カタログ6区分（testbasis://population/audit-criteria）
    thresholdChangeImpactCriteria.ts # 閾値変更影響の判定区分カタログ8区分（testdesign://threshold/change-impact-criteria）
    causeEffectCriteria.ts # 原因結果グラフ分析の判定区分カタログ20区分 CEG-01〜CEG-20（testbasis://cause-effect/analysis-criteria）
    decisionTableCriteria.ts # デシジョンテーブル設計の判定区分カタログ10区分 DTC-01〜DTC-10（testdesign://decision-table/analysis-criteria）
    pairwiseCriteria.ts # ペアワイズ設計の判定区分カタログ12区分 PWC-01〜PWC-12（testdesign://pairwise/analysis-criteria）
    scenarioFlowCriteria.ts # ユースケース／シナリオ設計の判定区分カタログ14区分 SFC-01〜SFC-14（testdesign://scenario-flow/analysis-criteria）
    testArchitectureDesignPrinciples.ts # テストコンテナ設計原則（分割軸8種 TAX-01〜TAX-08・責務定義項目9種 RFD-01〜RFD-09・優先度クラス3種 TPR-01〜TPR-03・スコープ宣言項目3種 TSC-01〜TSC-03）＋判定区分カタログ17区分 TAC-01〜TAC-17（testarch://container/design-principles）
    crossMatrixAuditCriteria.ts # 多軸マトリクス監査の判定区分カタログ17区分 CMX-01〜CMX-17（testdesign://cross-matrix/audit-criteria）
    deliverableConsistencyCriteria.ts # 成果物間整合性監査の判定区分カタログ17区分 DCC-01〜DCC-17（分母の母集団照合・裸の達成度%検出を含む）＋ 共通項目種別カタログ6種 DSI-01〜DSI-06 ＋ 読了状態語彙 ＋ 網羅率宣言の既定主語カタログ・達成度語彙（testdesign://deliverable/consistency-criteria）
    testDesignNotationCatalog.ts # ASTER参加要項が例示するFV表/NGT/ゆもつよマトリクスの3記法の仕様（何を表現するか・必須要素・既存resource/toolとの対応・出典）＋判定区分カタログ25区分 TDN-01〜TDN-25（testdesign://notation/catalog）
    coverageBalanceCriteria.ts  # audit_coverage_balance の判定区分カタログ13区分 CBC-01〜CBC-13＋用語集見出しキーワード・汎用語ストップリスト・独自用語候補の抽出規則 CBT-01〜CBT-04（testdesign://balance/coverage-balance-criteria。望ましい分布の基準値・目標比率は保持しない）
    inspectabilityCatalog.ts    # 検査実行状況（実行された検査／検査不能な検査）の静的カタログ。決定的検査が成立するための入力上の前提（実測方法・算出元・解消策）と、原文入力口を持つ19ツール分の検査エントリ表（既存判定区分ID・出力節ラベル・必要な前提ID）（testbasis://coverage/inspectability。新規の判定区分ID体系は作らない）
  tools/
    index.ts             # 全toolを登録
    generateTestPlan.ts   # create_test_plan ツール（zodスキーマ + renderTestPlan純関数、日本語15章構成で出力）
    reviewTestPlan.ts     # review_test_plan ツール（構造検査 + 意味的チェックリストの二層構成、renderTestPlanReview純関数）
    reviseTestPlan.ts     # revise_test_plan ツール（欠落章補完・マーカー正規化の機械的修正 + LLM向け書き換え指示、renderTestPlanRevision純関数）
    designBoundaryValues.ts          # design_boundary_values ツール（境界値分析、renderBoundaryValues純関数 + 再利用用 computeBoundaryRows export）
    designEquivalencePartitioning.ts # design_equivalence_partitioning ツール（同値分割、renderEquivalencePartitioning純関数 + 再利用用 listEquivalenceClasses export）
    reviewTestBasis.ts    # review_test_basis ツール（決定的検査 + 意味的チェックリスト/質問状/改善提案、renderTestBasisReview純関数）
    extractTestConditions.ts # extract_test_conditions ツール（4系統からのテスト条件導出・双方向カバレッジ検査、renderTestConditions純関数）
    generateTestCases.ts  # generate_test_cases ツール（決定的層 + 意味的層の二層構成、renderTestCases純関数 + 再利用用 testCaseSpecShape export）
    reviewTestSpecification.ts # review_test_specification ツール（3系統×双方向カバレッジの決定的検査 + 意味的チェックリスト/改善提案、renderTestSpecificationReview純関数）
    auditIdPopulation.ts  # audit_id_population ツール（テストベース定義済みID全量×宣言母集団の突き合わせで未宣言IDを検出、renderIdPopulationAudit純関数）
    reexpandThresholdChanges.ts # reexpand_threshold_changes ツール（閾値パラメータ表の変更前後2スナップショットを突き合わせ、境界値/同値分割を新旧再展開して影響を決定的に洗い出す、renderThresholdChangeReexpansion純関数）
    analyzeCauseEffect.ts # analyze_cause_effect ツール（仕様文＋原因・結果・制約モデルの整合性と仕様文本文による裏付けを決定的に検査、mermaid図と design_decision_table にそのまま渡せる DecisionTableSpec 形式の引き渡しJSON（同ツールの算出ロジックで往復照合済み）を出力、renderCauseEffectAnalysis純関数）
    designDecisionTable.ts # design_decision_table ツール（条件・水準・無効組合せ・ルールから全組合せ列挙→無効組合せ除外→同一動作列の圧縮(don't care導出)を決定的に行う、renderDecisionTable純関数 + 再利用用 computeDecisionTableRows / buildDecisionTableCoverageTargets export）
    designPairwise.ts    # design_pairwise ツール（因子・水準・禁則・seed行から全水準ペア列挙→禁則による到達不能ペア判定→ペア被覆組合せの決定的な貪欲法生成を行う、renderPairwise純関数 + 再利用用 computePairwiseRows / buildPairwiseCoverageTargets export）
    designScenarioFlows.ts # design_scenario_flows ツール（アクター・主フロー・代替/例外フローからシナリオ一覧を正常系/準正常系/異常系分類つきで決定的に展開し、フロー展開・機能ID通過・テスト条件との突合を検査する、renderScenarioFlows純関数 + 再利用用 computeScenarioFlows / buildScenarioFlowCoverageTargets export）
    designTestArchitecture.ts # design_test_architecture ツール（テスト条件群をテストコンテナへ束ね、責務・テストレベル・テストタイプ・優先度クラス・担当観点カテゴリ・テストスコープの宣言と帰属実体を双方向で照合し、帰属率・レベル/タイプ/優先度クラスの分布・コンテナ別テストサイズ分布・条件→ケースのトレーサビリティを分母つきで算出する、renderTestArchitecture純関数 + 再利用用 computeTestArchitecture export）
    designTestData.ts    # design_test_data ツール（データ区分ごとのライフサイクル状態・遷移から、データ区分×状態マトリクス・未使用状態/遷移の検出・データ↔ケースの供給トレーサビリティ・同一データを更新する複数ケースの排他検出・状態/遷移被覆を決定的に算出する、renderTestData純関数 + 再利用用 computeTestDataDesign / buildTestDataCoverageTargets export）
    auditCrossMatrix.ts  # audit_cross_matrix ツール（任意の2軸以上を汎用の軸データとして受け取り、軸ペアの直積表を決定的に生成して空行・空列＝片側にしかない要素を列挙する。充填率は分母を明示して算出し、軸母集団の縮退とテストベース本文の裏付けまで併せて照合する、renderCrossMatrixAudit純関数）
    auditDeliverableConsistency.ts # audit_deliverable_consistency ツール（複数成果物を突き合わせ、参照テストベース文書リストの差分・IDの成果物間相互参照の解決性・章節参照の実在性・同一項目の記述差分を決定的に検出する。件数・網羅率の宣言は本文の列挙実体と照合し、任意入力未指定の検査は「検査不能（要確認）」として出力する、renderDeliverableConsistencyAudit純関数）
    auditTestDesignNotations.ts # audit_test_design_notations ツール（FV表・NGT・ゆもつよマトリクスの各記法内検査＋記法間の相互参照・テスト条件母集団照合を決定的に行う。網羅率/充填率の宣言は分母を明示して実測と照合し、母集団未宣言時は裏付け不能として指摘する。未投入の記法は生成指示のみを返す、renderTestDesignNotationAudit純関数）
    auditCoverageBalance.ts    # audit_coverage_balance ツール（観点カテゴリ別/技法別/テストレベル別のケース数分布とクロス表を決定的に集計し、分布は観測値として提示。合否は宣言と実体の食い違い（未知の区分ID・宣言件数と実集計の不一致・計上ケースIDの本文実在性）にのみ付ける。あわせて独自用語の定義有無を検査、renderCoverageBalanceAudit純関数）
    analyzeRequirements.ts # analyze_requirements ツール（要件分析・品質特性抽出・曖昧さ検出。要件ID体系／根拠位置の対応表と指摘表を対処優先度スコア降順・既定上位20件＋省略件数明示で返す）
    deriveTestPurposes.ts # derive_test_purposes ツール（依頼者の期待→テスト要求→テスト目的の導出チェーン。目的IDを以降の観点・テストタイプ・優先度へ貫通させる、フレーム resource `testplan://purpose/derivation-frame`）
    auditBasisContradictions.ts # audit_basis_contradictions ツール（文書間で同一対象について異なる記述をしている箇所を判定区分 `BC-01`〜`BC-10` で決定的に検出。対象文書数0のときは全区分を検査不能として明示する）
    designConfigMatrix.ts # design_config_matrix ツール（OS／ブラウザ／解像度／機種等の構成因子からシングル／ペア／フル被覆を選択し、絞り込み理由の必須記入を検査。`CFG:` プレフィックスの網羅対象として generate_test_cases へ引き継げる）
    analyzeExecutionOrder.ts # analyze_execution_order ツール（依存関係のトポロジカルソートによる実行順序・並列wave決定、循環依存の代表閉路提示、CPMによるクリティカルパス／スラック算出、リソース競合検出。判定区分 `EOC-01`〜`EOC-27`）
    analyzeDataFlowTiming.ts # analyze_data_flow_timing ツール（構成要素間のデータ授受とタイミングをシーケンスとして構造化し、授受の片側欠落・順序矛盾・タイミング制約の未充足を決定的に検査）
    selectRegressionSuite.ts # select_regression_suite ツール（選択／非選択の理由列挙、非選択となった高リスク項目の全件明示、テストサイズ分布と推定実行時間、前バージョンスイートとの差分照合。判定区分 `RSC-01`〜`RSC-20`）
    generateUserStoryMap.ts # generate_user_story_map ツール（ドメイン分析→ペルソナ4象限→ユーザーストーリーマップ5階層→テスト要求(Before/After)導出。extract_test_conditions の stakeholder 由来条件へ引き渡す）
    generateBusinessRequirementModel.ts # generate_business_requirement_model ツール（業務側の「システム化の目的→業務ユースケース→業務フロー→駆動する情報」4層モデルを機能IDの章立てに従属せず再構成。判定区分 `BRC-01`〜`BRC-15`）
    generateExploratoryCharters.ts # generate_exploratory_charters ツール（探索的テストのチャーター設計。チャーターID／観点区分／由来参照／未カバー／タイムボックス／主観語の決定的検査 + ミッション言語化の意味的層）
  prompts/
    index.ts             # 全promptを登録
    testPlanInterview.ts  # test_plan_interview プロンプト（質問形式の収集ガイド + buildInterviewPrompt純関数）
    requirementsAnalysisInterview.ts # requirements_analysis_interview プロンプト（buildRequirementsInterviewPrompt純関数）
    testDesignInterview.ts # test_design_interview プロンプト（buildTestDesignInterviewPrompt純関数）
    exploratoryCharterInterview.ts # exploratory_charter_interview プロンプト（buildExploratoryCharterInterviewPrompt純関数）
    personaJourneyInterview.ts # persona_journey_interview プロンプト（buildPersonaJourneyInterviewPrompt純関数）
    interviewTopic.ts    # interview prompt の共有型と純関数（InterviewTopic型・collectToからの入力トップレベルキー抽出 extractCollectToRootKeys・本文レンダリング buildInterviewPromptText）。既存5本は移行せず、以下の新規7本のみが利用する
    testConditionInterview.ts # test_condition_interview プロンプト（extract_test_conditions 向け、buildTestConditionInterviewPrompt純関数）
    testArchitectureInterview.ts # test_architecture_interview プロンプト（design_test_architecture 向け、buildTestArchitectureInterviewPrompt純関数）
    scenarioFlowInterview.ts # scenario_flow_interview プロンプト（design_scenario_flows 向け、buildScenarioFlowInterviewPrompt純関数）
    testSpecificationReviewInterview.ts # test_specification_review_interview プロンプト（review_test_specification 向け、buildTestSpecificationReviewInterviewPrompt純関数）
    idPopulationAuditInterview.ts # id_population_audit_interview プロンプト（audit_id_population 向け、buildIdPopulationAuditInterviewPrompt純関数）
    thresholdChangeInterview.ts # threshold_change_interview プロンプト（reexpand_threshold_changes 向け、buildThresholdChangeInterviewPrompt純関数）
    dataFlowTimingInterview.ts # data_flow_timing_interview プロンプト（analyze_data_flow_timing 向け、buildDataFlowTimingInterviewPrompt純関数）
  testBasisAnalysis.ts   # テストベース決定的検査の共有純関数群（ID重複・未解決参照・プレフィックス逸脱・曖昧語・数量表現）。analyze_requirements からも再利用予定
  testConditionAnalysis.ts # テスト条件の決定的検査の共有純関数群（カバレッジマトリクス・観点未使用・ID重複/欠番・derivedFrom未解決参照・リスクスコア算出）
  testCaseAnalysis.ts    # テストケースの決定的検査の共有純関数群（網羅対象ユニバース構築・網羅率カウント・網羅対象宣言のケース本文からの裏付け検査・引用文言/IDのテストベース実在照合（括弧引用の抽出 extractQuotedStrings は testBasisGrounding.ts が正本で、ここは re-export）・トレーサビリティ・ID重複/欠番・未解決参照・主観語/空欄/手順粒度/直値埋め込み検査・技法推奨）
  documentDigest.ts      # documents / testBasisDocuments を受け取るツール共通の入力ダイジェスト純関数群（文字数・行数・見出し数・検出ID数・数値トークン数の集計と、検出ID0件/プレフィックス過少による抜粋投入の検出）
  testBasisGrounding.ts  # design_* 系8ツールが共有する「宣言した文言・IDのテストベース実在照合」の純関数群（判定区分 TBG-01〜TBG-04 を module 定数として保持・zod入力口 testBasisDocumentsInputShape・照合対象の展開と重複除去・鍵括弧引用の抽出・正規化後の包含判定・節描画）。正規化規則は groundingNormalization.ts、サニタイズは documentDigest.ts が正本。testBasisDocuments 未指定時は無言合格にせず「検査不能(要確認)」として出す
  inspectabilityAnalysis.ts # 「本入力で実際に実行された決定的検査／検査不能だった決定的検査」の対照表の純関数群（入力ダイジェストからの共通8シグナル算出・前提の成立判定と実測値の連結・節描画）。前提が未供給の検査は `(未計測)`＋[high]警告として出し、検査可能率などの百分率は出さない
  testSpecificationAnalysis.ts # テスト仕様書の決定的検査の共有純関数群（要件ID母集合抽出・derivedFrom双方向カバレッジ・未知リスク/条件参照・ID表記ゆれ・優先度分布・前提条件プレースホルダー・手順と期待結果のバランス・宣言キーワード検査）
  derivedFromRefs.ts     # derivedFrom（要件/リスク/ステークホルダー/ガイドワードの参照種別付き構造化参照）の正規化・照合・表示整形の共有純関数群とzodスキーマ
  idPopulationAnalysis.ts # ID母集団監査の決定的検査の共有純関数群（定義済みID抽出・母集団突き合わせ・未宣言/除外/母集団未定義ID・文書別反映率・母集団間差分）
  thresholdChangeAnalysis.ts # 閾値変更影響再展開の決定的検査の共有純関数群（パラメータ差分・境界値/同値クラスの新旧再展開・参照インデックス・失効網羅対象検出・成果物別影響判定・サマリ集計）
  causeEffectAnalysis.ts # 原因結果グラフ分析の決定的検査の共有純関数群（グラフ構築・孤立原因/導出されない結果/循環検出・制約の指定不正と矛盾・真偽組合せの全列挙とルール圧縮・結果の可変性検査・引用の仕様文実在照合・未モデル化文と論理接続語の検出・mermaid生成・デシジョンテーブル引き渡し構築）
  crossMatrixAnalysis.ts # 多軸マトリクス監査の決定的検査の共有純関数群（軸ペア解決・直積表構築・空行/空列検出・除外宣言の適用・充填率/行被覆率/列被覆率の算出・未宣言リンク/重複ID/自軸内リンク/片方向リンク/完全孤立要素の検出・軸母集団の縮退検出・テストベース本文との双方向裏付け照合・宣言充填率との照合・サマリ集計）
  deliverableConsistencyAnalysis.ts # 成果物間整合性監査の決定的検査の共有純関数群（成果物索引と呼称解決・参照テストベース文書の抽出と読了/未読マトリクス構築・宣言リストとの照合・未読宣言文書由来IDの実参照検出・IDレンジ展開と成果物間相互参照索引・対応主張の裏付け照合・後続未参照IDの検出・章節参照の実在性と見出しラベル照合・同一IDの単位別異値と2-gram包含率による記述乖離・件数/網羅率宣言と本文列挙実体の照合・共通項目列挙の片側欠落・指摘の安定採番とサマリ集計）
  testDesignNotationAnalysis.ts # FV表/NGT/ゆもつよマトリクス監査の決定的検査の共有純関数群（FV表: ID重複/欠番・検証内容未記入/定型語のみ検出・機能母集団との双方向照合・被覆率算出。NGT: ノードID重複・親子循環検出・ルート数検査・テスト条件に落ちない葉検出・縮退枝/粒度不揃い検出・葉深さ偏り検出・観点カテゴリIDとの双方向照合・葉ノード数算出。ゆもつよマトリクス: 行列ID重複・除外理由のない空セル検出・空行/空列検出・テスト条件母集団との双方向照合・充填率算出。記法間: FV↔NGT・ゆもつよ↔NGTの相互参照照合、3記法とテスト条件母集団の差分検出）
  coverageBalanceAnalysis.ts   # 網羅バランス・用語定義監査の決定的検査の共有純関数群（分布: 観点カテゴリ/技法/テストレベル別の集計・0件区分と未指定行の保持・構成比算出・観点×テストレベルのクロス集計・集中度の観測値算出。宣言と実体の照合: 未知の観点カテゴリID/技法ID検出・分布軸の未宣言検出・宣言件数と実集計の照合・本文中ケースIDの抽出と双方向照合。用語: 用語集セクション検出・用語定義抽出・既知カタログ用語集合の構築・独自用語候補の抽出4規則・定義欠落/未使用定義/重複定義/表記ゆれの検査）
test/
  generateTestPlan.test.ts        # renderTestPlan()の単体テスト
  reviewTestPlan.test.ts          # renderTestPlanReview()の単体テスト
  ambiguityLexicon.test.ts        # 曖昧語レキシコン構造データの単体テスト
  reviseTestPlan.test.ts          # renderTestPlanRevision()の単体テスト
  testPlanTemplate.test.ts        # テンプレート構造データの単体テスト
  jstqbGlossary.test.ts           # 用語集構造データの単体テスト
  testPlanReviewChecklist.test.ts # チェックリスト構造データの単体テスト
  testPlanInterview.test.ts       # buildInterviewPrompt()の単体テスト
  designBoundaryValues.test.ts          # renderBoundaryValues()の単体テスト
  designEquivalencePartitioning.test.ts # renderEquivalencePartitioning()の単体テスト
  reviewTestBasis.test.ts         # renderTestBasisReview()の単体テスト
  testBasisAnalysis.test.ts       # テストベース決定的検査の共有純関数群の単体テスト
  testBasisReviewChecklist.test.ts # テストベースレビューチェックリスト構造データの単体テスト
  extractTestConditions.test.ts   # renderTestConditions()の単体テスト
  testConditionAnalysis.test.ts   # テスト条件決定的検査の共有純関数群の単体テスト
  testPerspectiveCatalog.test.ts  # テスト観点カタログ構造データの単体テスト
  guidewordDictionary.test.ts     # ガイドワード辞書構造データの単体テスト
  riskAnalysisFrame.test.ts       # リスク分析フレーム構造データの単体テスト
  generateTestCases.test.ts       # renderTestCases()の単体テスト
  testCaseAnalysis.test.ts        # テストケース決定的検査の共有純関数群の単体テスト
  documentDigest.test.ts          # 入力ダイジェスト純関数群の単体テスト
  testTechniqueCatalog.test.ts    # テスト技法カタログ構造データの単体テスト
  testDesignInterview.test.ts     # buildTestDesignInterviewPrompt()の単体テスト
  reviewTestSpecification.test.ts # renderTestSpecificationReview()の単体テスト
  testSpecificationAnalysis.test.ts # テスト仕様書決定的検査の共有純関数群の単体テスト
  testSpecificationReviewChecklist.test.ts # テスト仕様書レビューチェックリスト構造データの単体テスト
  idPopulationAnalysis.test.ts    # ID母集団監査決定的検査の共有純関数群の単体テスト
  auditIdPopulation.test.ts       # renderIdPopulationAudit()の単体テスト
  crossMatrixAnalysis.test.ts     # 多軸マトリクス監査決定的検査の共有純関数群の単体テスト
  auditCrossMatrix.test.ts        # renderCrossMatrixAudit()の単体テスト
  crossMatrixAuditCriteria.test.ts # 多軸マトリクス監査判定区分カタログ構造データの単体テスト
  deliverableConsistencyAnalysis.test.ts # 成果物間整合性監査決定的検査の共有純関数群の単体テスト
  auditDeliverableConsistency.test.ts # renderDeliverableConsistencyAudit()の単体テスト
  deliverableConsistencyCriteria.test.ts # 成果物間整合性監査判定区分カタログ構造データの単体テスト
  idPopulationAuditCriteria.test.ts # ID母集団監査判定区分カタログ構造データの単体テスト
  thresholdChangeAnalysis.test.ts # 閾値変更影響再展開の決定的検査の共有純関数群の単体テスト
  reexpandThresholdChanges.test.ts # renderThresholdChangeReexpansion()の単体テスト
  thresholdChangeImpactCriteria.test.ts # 閾値変更影響判定区分カタログ構造データの単体テスト
  designDecisionTable.test.ts     # computeDecisionTableRows() / buildDecisionTableCoverageTargets() / renderDecisionTable()の単体テスト
  decisionTableCriteria.test.ts   # デシジョンテーブル設計判定区分カタログ構造データの単体テスト
  designPairwise.test.ts          # computePairwiseRows() / buildPairwiseCoverageTargets() / renderPairwise()の単体テスト
  pairwiseCriteria.test.ts        # ペアワイズ設計判定区分カタログ構造データの単体テスト
  designTestArchitecture.test.ts  # computeTestArchitecture() / renderTestArchitecture()の単体テスト
  testArchitectureDesignPrinciples.test.ts # テストコンテナ設計原則・判定区分カタログ構造データの単体テスト
  testDesignNotationCatalog.test.ts # FV表/NGT/ゆもつよマトリクス記法カタログ・判定区分カタログ構造データの単体テスト
  auditTestDesignNotations.test.ts # renderTestDesignNotationAudit()の単体テスト
  coverageBalanceCriteria.test.ts # 網羅バランス・用語定義監査の判定区分カタログ構造データの単体テスト
  coverageBalanceAnalysis.test.ts # 網羅バランス・用語定義監査の決定的検査純関数群の単体テスト
  auditCoverageBalance.test.ts # renderCoverageBalanceAudit()の単体テスト
```

上記ツリーのうち **`resources/` と `test/` の列挙は代表例であり網羅ではない**（実体は resource 42ファイル / 41 URI、テスト 113ファイル）。完全な一覧は `ls src/resources/ test/` と `npx @modelcontextprotocol/inspector --cli node dist/server.js --method resources/list` で取得すること。`tools/` と `prompts/` は全数（tool 31本 / prompt 12本＋共有 `interviewTopic.ts`）を記載している。

テストの命名規約: `test/<name>.test.ts` は `src/<name>.ts` / `src/tools/<name>.ts` / `src/resources/<name>.ts` のいずれかに1対1で対応する。`test/integration/` のみ結合テスト（ツールチェーン通し・MCPプロトコル経由の起動・登録数の三者一致）。

## 拡張パターン（Test Analysis・Test Design ほか各工程の tool 追加）

新しい機能を追加する際は、`src/resources/<name>.ts` + `src/tools/<name>.ts` を新設し、`resources/index.ts` / `tools/index.ts` にそれぞれ1行の登録を追加するだけでよい。resource/tool追加時は `server.ts` 本体には手を入れない。プロンプトのような新カテゴリを足す場合のみ、`registerResources`/`registerTools` と同型の登録関数（`src/prompts/index.ts` の `registerPrompts`）を新設し、`server.ts` に1行だけ追加する。プラグインローダーやレジストリのような抽象化は、モジュール数が増えて明示的な登録リストが煩雑になるまで導入しない。

## 動作確認

- `npm test` でレンダリングロジックの単体テスト
- `npx @modelcontextprotocol/inspector --cli node dist/server.js --method resources/list` / `--method tools/list` / `--method prompts/list` / `--method tools/call --tool-name create_test_plan --tool-arg projectName=... --tool-arg scope=...` / `--method prompts/get --prompt-name test_plan_interview` でMCPプロトコル経由の動作確認
- 実クライアント（Claude Desktop / Claude Code）のMCP設定に `command: "node"`, `args: ["<path>/dist/server.js"]` を追加して確認
