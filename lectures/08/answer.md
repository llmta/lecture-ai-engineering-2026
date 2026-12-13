# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 2は不合格、それ以外合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：削除ありでは出典の指示が消えたため、モデルが 第N回・PDF p.N を書かなくなり、citation_rate・expected_lecture_rate・pass_rate がすべて 0 なった。
- 気づき・疑問：agent.pyの削除欄を先頭#にするとstep2は合格になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：予備のモデル（`gemini-3.1-flash-lite`）で同じゲートを 3 回まわし、ベースラインと比べます。
- 結果：
| 品質 | 退行ケースの合格率:同じで１、出典付与率：同じで1 |
| 速さ | `latency_sec`：予備モデルは1.6倍遅い、`latency_sec_median`：予備モデルの方が大きい、`latency_sec_max`：予備モデルの方が大きい|
| 使う量 | `requests_per_question`同じで2、`input_tokens`：ほぼ同じ、`output_tokens`：予備モデルがやや多め |
| 版 | `model_version`：gemini-3.5-flash-lite（ベースライン）、gemini-3.1-flash-lite（予備モデル） |
- 気づき・疑問：コストと時間は少し多いが品質が同じでゲートとして使える。
