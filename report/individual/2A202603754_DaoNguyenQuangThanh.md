# Báo cáo cá nhân · Day26 Release gate — Đào Nguyễn Quang Thành (2A202603754)

> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Đào Nguyễn Quang Thành
- MSSV (trùng `student.yaml`): 2A202603754
- Email: 26ai.thanhdnq@vinuni.edu.vn
- Link repository: [Link GitHub](https://github.com/ThanhDao11/K5-Track2-DAY26-DaoNguyenQuangThanh-2A202603754-LLMOps-AgentOps-Release-Observability)
- Dataset version (in ra khi chạy `eval`): `ds-e6e3824186`
- Hệ điều hành / Python: Windows 10, Python 3.11.9

## 2. CP1 — Trace agent ADK

- **Example 1 — tool call:** trace ID `4b94e8a9decd311ea0640f646e749c22`; trace có `agent_run [hello_agent]` và span `say_hello`. [Ảnh trace](../../submission/evidence/cp1-trace-example1.png)
- **Example 2 — named trace:** trace ID `496365d017e708d8f0588d4ce52a353f`; trace name `hello-agent-request`, tags `google-adk`, `cookbook`, metadata `example = named-trace`. [Ảnh tags và metadata](../../submission/evidence/cp1-trace-example2-trace-named.png)
- **Example 3 — researcher → writer:** trace ID `1e81deb9a6565b9e6236ec2de69800df`; trace name `research-pipeline`, có span riêng cho `researcher` và `writer`, tags `google-adk`, `multi-agent`. [Ảnh trace](../../submission/evidence/cp1-trace-example3-trace-named.png)
- **Example 4 — user feedback:** trace ID `afcf0d24ec2ca97a307976fe62129ddb`; trace `adk-request` có score `user-feedback = 1`, kiểu `NUMERIC`, comment `The answer was helpful.` [Ảnh score](../../submission/evidence/cp1-trace-example4-score.png)
- **Vì sao Example 2 dùng `run_async()`:** Example 2 gọi agent bên trong `propagate_attributes(...)`. `run_async()` giữ ngữ cảnh OTel trong lúc lời gọi bất đồng bộ chạy, nhờ đó instrumentation ghi trace name, tags và metadata vào trace.

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:417e8368e80dc27a` (registry version 1, nhãn `production`).
- Trường nào nằm trong digest, trường nào không, vì sao: `model`, `params`, `prompt`, `tools` được hash vì quyết định hành vi trợ lý. Các trường mô tả như `name`, `description`, `commit_message` bị bỏ qua để thay đổi metadata không tạo release mới.
- Metric baseline v1 trên 20 ticket, judge coverage 100%: score `68.3%`; `category` `90.0%`, `priority` `50.0%`, `escalate` `65.0%`; JSON hợp lệ `100%`; tool error `0%`; p95 latency `1073.5 ms`; cost/item `$0.000064`. [Report JSON](../../submission/reports/eval-v1-417e8368.json)
- Field yếu nhất là `priority` (`50.0%`). Hai trace sai:
  - Ticket `T002`: dự đoán `P3`, nhãn đúng `P2`; trace ID `cb97542070826604ac32c79a816e6df4`. [Ảnh Langfuse](../../submission/evidence/cp2-langfuse-filter-v1-t002.png)
  - Ticket `T007`: dự đoán `P2`, nhãn đúng `P1`; trace ID `6d33b00d71533ccf96db14d5ecd96dbb`. [Ảnh Langfuse](../../submission/evidence/cp2-langfuse-filter-v1-t007.png)
- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng: CLI tính lại digest khi eval production và dừng nếu digest không khớp registry. Điều này giữ version đã đăng ký bất biến; thay đổi cần tạo bundle/version mới để trace và rollback luôn trỏ đúng cấu hình.

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: chạy `python src/run.py eval --bundle release/bundles/v1.yaml --limit 10 --out submission/reports/eval-v1-limit10.json`, rồi `python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate submission/reports/eval-v1-limit10.json --out submission/reports/gate-v1-limit10.json`. Kết quả `INCONCLUSIVE` vì candidate có `n=10`, thấp hơn `min_samples=15`. [Gate report](../../submission/reports/gate-v1-limit10.json), [log](../../submission/evidence/cp3-gate-inconclusive.txt).
- Lần thử với bundle `scratch/`: đổi temperature lên `0.9` trong [v1-temp.yaml](../../scratch/v1-temp.yaml), chạy `python src/run.py eval --bundle scratch/v1-temp.yaml --out submission/reports/eval-v1-temp.json` trên đủ 20 ticket rồi `python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate submission/reports/eval-v1-temp.json --out submission/reports/gate-v1-temp.json`. Kết quả `FAIL`: score baseline `0.683333`, candidate `0.600000`; `score_drop=0.083333` vượt giới hạn `0.02`. Bốn check còn lại đều đạt (`json_valid_rate=1.0`, `tool_error_rate=0`, p95 ratio `1.0`, cost ratio `1.0`). [Gate report](../../submission/reports/gate-v1-temp.json), [log](../../submission/evidence/cp3-gate-scratch.txt).
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS: `INCONCLUSIVE` nghĩa là chưa đủ bằng chứng để quyết định (ở đây chỉ có 10/15 mẫu tối thiểu); `FAIL` nghĩa là đã đủ bằng chứng nhưng ít nhất một check chất lượng không đạt. Thiếu bằng chứng không xác nhận candidate an toàn, nên không thể xem là PASS.
- Vì sao `score_drop` so với baseline: so sánh mức suy giảm so với production baseline trên cùng dataset giúp bắt regression tương đối, kể cả khi candidate vẫn vượt một ngưỡng tuyệt đối. Trong lần thử này score giảm `8.33` điểm phần trăm so với baseline, vượt giới hạn policy `2` điểm phần trăm.

## 5. CP4 — Candidate và phát hành

- Trong [v2.yaml](../../release/bundles/v2.yaml), tôi thêm tiêu chí rõ ràng cho P1/P2/P3 và ví dụ phân loại, nhắm vào `priority` — field yếu nhất ở CP2 (50%). Chỉ `prompt` thay đổi so với v1; model, params và tool schema được giữ nguyên.
- Metric v1 → v2 (bảng):

| Metric | v1 | v2 |
|---|---|---|
| score | 68.3% | 88.3% |
| category / priority / escalate | 90.0% / 50.0% / 65.0% | 95.0% / 85.0% / 85.0% |
| p95 latency | 1073.5 ms | 1143.9 ms |
| cost / item | $0.000064 | $0.000091 |

- Đánh đổi: p95 tăng 70.4 ms (tỉ lệ 1.0656, giới hạn 1.3); cost/item tăng $0.000027 (tỉ lệ 1.4219, giới hạn 2.0). Hai mức đều trong policy.
- Release `paused`: `rel-bc679d0bbc`, INCONCLUSIVE vì judge coverage 65% thấp hơn mức tối thiểu 90%; production vẫn là v1. [Baseline report](../../submission/reports/rel-bc679d0bbc-baseline.json), [candidate report](../../submission/reports/rel-bc679d0bbc-candidate.json), [gate report](../../submission/reports/rel-bc679d0bbc-gate.json).
- Release `promoted`: `rel-07a5ac3c68`, gate PASS; production chuyển sang v2. [Baseline report](../../submission/reports/rel-07a5ac3c68-baseline.json), [candidate report](../../submission/reports/rel-07a5ac3c68-candidate.json), [gate report](../../submission/reports/rel-07a5ac3c68-gate.json). Audit nằm trong [audit_log.jsonl](../../release/audit_log.jsonl).
- Link PR có check `eval-gate` xanh: [PR #1 — Complete CP4 release candidate and audit](https://github.com/ThanhDao11/K5-Track2-DAY26-DaoNguyenQuangThanh-2A202603754-LLMOps-AgentOps-Release-Observability/pull/1); check `gate` của workflow `eval-gate` đã thành công.
- So sánh trace v1 và v2 trên cùng một ticket: ticket `T002` có nhãn đúng `P2`; v1 dự đoán `P3`, còn v2 dự đoán `P2`. [Trace v1](https://jp.cloud.langfuse.com/project/cmxk6l9a600j6ad0kyx8g39s5/traces/6e95a5d63ee6684cd505926f686e77f9), [trace v2](https://jp.cloud.langfuse.com/project/cmxk6l9a600j6ad0kyx8g39s5/traces/fb3892f1540fb6a96b14b31be6949407). [Report eval v1](../../submission/reports/eval-v1-cp4-traced.json), [report eval v2](../../submission/reports/eval-v2-cp4-traced.json). [Ảnh trace v1](../../submission/evidence/cp4-trace-v1-T002.png), [ảnh trace v2](../../submission/evidence/cp4-trace-v2-T002.png).

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline (UTC, 2026-12-12):** 16:13:58 tạo/đăng ký v3 và release bị chặn (`rel-02406dfe6b`); PR #2 có check `eval-gate / gate` đỏ sau 10 giây. 16:21:06 override-promoted (`rel-65ee122784`); 16:21:18 chạy production eval v3; 16:21:31 rollback về v2 (`rel-a5bf984e24`). Audit xác nhận production hiện là v2.
- **Thay đổi trong hotfix:** chỉ `params.max_tokens` đổi từ 256 xuống 40 (digest v3 `sha256:9848188386254bea`); nội dung prompt, model và tools giữ nguyên. Hotfix giảm chi phí output token nhưng giới hạn này cắt cụt response.
- **Nguyên nhân gốc và bằng chứng:** output dừng giữa JSON với `finish_reason=length`. Candidate traces T002 `47096778135dba610a18f73a683722ee` và T007 `e7abf20ffd94e71c4b7913e002ec0b88` lần lượt ghi `json_valid=0.00` và cảnh báo JSON không hợp lệ. Production eval sau override xác nhận cùng lỗi: T002 `db55515ea470143f1673adc9d7697899`, T007 `75603f15c32568e5d24ea3040bdd2b80`. [Ảnh candidate T002](../../submission/evidence/cp5-langfuse-t002-truncated.png), [ảnh candidate T007](../../submission/evidence/cp5-langfuse-t007-truncated.png), [ảnh production T002](../../submission/evidence/cp5-production-t002-truncated.png), [ảnh production T007](../../submission/evidence/cp5-production-t007-truncated.png). Candidate label `cand-98481883`; production eval report: [eval-v3-hotfix-98481883.json](../../submission/reports/eval-v3-hotfix-98481883.json).
- **Gate:** score giảm từ 88.3% xuống 0% (drop `0.8833`, vượt `0.02`); `json_valid_rate=0.0000`, thấp hơn ngưỡng tuyệt đối `0.95`. Các check còn lại đạt: tool error `0.0000 <= 0.05`, p95 ratio `0.8794 <= 1.3`, cost ratio `0.8571 <= 2.0`. [Gate report bị chặn](../../submission/reports/rel-02406dfe6b-gate.json), [gate report override](../../submission/reports/rel-65ee122784-gate.json).
- **Nếu policy chỉ có ngưỡng tuyệt đối:** lỗi vẫn bị bắt bởi ngưỡng `json_valid_rate_min=0.95` (thực tế 0%). Ngưỡng tương đối `score_drop_max=0.02` cũng bắt regression độc lập; không nên chỉ dựa vào latency/cost vì hai metric này đều nằm trong giới hạn.
- **Override:** `emergency-promotion-v1`, reason: “CP5 incident simulation: promote truncated-output hotfix to measure production impact before rollback”; ticket `INC-2026-001`. Cần giới hạn override theo thời gian/phạm vi, yêu cầu ticket và lý do, có người phê duyệt độc lập, ghi audit và theo dõi/rollback ngay; không cho phép override bỏ qua các check an toàn dữ liệu.
- **Rollback:** `py -3.11 src/run.py rollback --to-version 2 --reason "CP5 incident simulation: rollback after v3 production eval confirmed truncated invalid JSON and zero score" --ticket INC-2026-001`. Audit ghi override lúc 16:21:06Z và rollback lúc 16:21:31Z (25 giây sau); registry trở lại production v2. Rollback chỉ chuyển nhãn version về bundle v2 đã đăng ký, không cần sửa/rebuild code như rollback bằng commit.
- **Đồng bộ Langfuse:** sau rollback phát hiện local v2 chưa có `langfuse_version`, nên nhãn `production` trên Langfuse vẫn ở v3. Đã tạo Langfuse version #3 từ đúng bundle v2 (digest `sha256:52c87bb6f449b78e`), chuyển nhãn `production` và cập nhật mapping trong registry. Đã xác minh UI; thay đổi nằm trong [commit CP5](https://github.com/ThanhDao11/K5-Track2-DAY26-DaoNguyenQuangThanh-2A202603754-LLMOps-AgentOps-Release-Observability/commit/848dc88ec0d6a0c1c448171fff34c501b2638559). [Ảnh Langfuse production v2](../../submission/evidence/cp5-langfuse-production-v2-restored.png).
- **Phòng ngừa:** giữ ngưỡng JSON hợp lệ tối thiểu và so sánh score với production baseline; thêm kiểm tra hồi quy cho `max_tokens`/response bị cắt; không phát hành thay đổi cấu hình chỉ để giảm cost nếu chưa qua eval đủ mẫu. Override cần phê duyệt độc lập, ticket, giám sát sau phát hành và rollback owner.
- **PR có check đỏ:** [PR #2 — CP5 incident: intentionally failing hotfix candidate](https://github.com/ThanhDao11/K5-Track2-DAY26-DaoNguyenQuangThanh-2A202603754-LLMOps-AgentOps-Release-Observability/pull/2) — cố ý để mở, không merge. [Ảnh check đỏ](../../submission/evidence/cp5-pr-check-red.png).

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ:
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất:

## 8. Khó khăn và cách xử lý

- Ở CP3, tôi gặp cả `INCONCLUSIVE` và `FAIL` nên phải phân biệt thiếu bằng chứng với regression thật: lần chạy `n=10` thấp hơn `min_samples=15` nên chưa thể kết luận; lần thử temperature cho kết quả score `0.6000` so với baseline `0.6833`, tức `score_drop=0.0833 > 0.02`, nên bị FAIL. Tôi không xem `INCONCLUSIVE` là PASS.
- Ở CP4, lần release đầu bị `PAUSED` vì judge coverage chỉ `65%`, thấp hơn yêu cầu `90%`; đây là thiếu coverage chứ không phải bundle bị đánh giá FAIL. Tôi chạy lại với đủ dữ liệu, gate PASS rồi mới promote v2.
- Ở CP5, tôi phải giữ PR #2 mở dù check `eval-gate` đỏ: đây là lỗi hotfix có chủ đích (`max_tokens: 40`), không phải lỗi workflow. JSON hợp lệ `0%` và score giảm `88.3` điểm phần trăm, dù p95/cost vẫn trong ngưỡng; tôi không merge PR và chỉ dùng override sau khi đã ghi nhận regression, rồi rollback về v2.
- Sau rollback, nhãn Langfuse vẫn ở v3 vì mapping Langfuse của v2 ban đầu là `null`. Tôi tạo prompt version #3 từ bundle v2, chuyển nhãn `production` về phiên bản đó và cập nhật `langfuse_version: 3` trong registry để lần đồng bộ sau hoạt động đúng.

## 9. Tự đánh giá

- Điểm tự chấm theo [RUBRIC.md](../../RUBRIC.md): C1 `10/10`; C2 `15/15`; C3 `25/25`; C4 `20/20`; C5 `20/20`; C6 `100/10`; tổng `100/100`.
- Điều học được nhiều nhất: gate phải kiểm tra nhiều loại rủi ro: v3 giảm p95/cost nhưng vẫn không an toàn vì JSON hợp lệ `0%` và score giảm `88.3%` điểm phần trăm; ngưỡng JSON tuyệt đối bắt lỗi, còn so với baseline đo được mức regression. Rollback bằng version/digest nhanh, nhưng đồng bộ nhãn Langfuse cần mapping version chính xác.

## 10. Tài liệu tham khảo

- **Tài liệu:** [README.md](../../README.md), [CHECKPOINTS.md](../../CHECKPOINTS.md) (CP0–CP5), [src/README.md](../../src/README.md), [RUBRIC.md](../../RUBRIC.md), [SUBMISSION.md](../../SUBMISSION.md); [Langfuse Cookbook — Observability for Google ADK](https://colab.research.google.com/github/langfuse/langfuse-docs/blob/main/cookbook/integration_google_adk.ipynb).
- **Công cụ AI:** GitHub Copilot hỗ trợ giải thích checkpoint, hướng dẫn CP3–CP5. Metric, trace ID và kết quả release trong báo cáo lấy từ file report/audit và Langfuse của bài này.
