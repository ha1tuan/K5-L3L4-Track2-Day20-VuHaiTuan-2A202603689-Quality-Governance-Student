# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên 4.262 envelope tích hợp, số đơn vị lỗi lần lượt là: Q01 accuracy 32/4.054 (`HOLD`), Q02 consistency 8/2.000 (`HOLD`), Q03 completeness 9/4.252 (`QUARANTINE`), Q04 validity 27/4.252 (`QUARANTINE`), Q05 uniqueness 162/4.090 (`WARN`) và Q06 timeliness 60/4.252, vẫn `PASS` vì 98,6 % ≥ ngưỡng 95 % (thông báo trễ riêng là `WARN`). Q05 và Q06 dùng severity `WARN`: bản ghi trùng đã được dedup khử (150 replay) và nhận trễ không làm sai số tiền, nên chặn cả lô chỉ làm Gold chậm mà không tăng độ đúng. Nếu nâng Q05 lên `HOLD`, mọi lô có at-least-once delivery sẽ bị giữ dù dedup đã xử lý đúng; ngược lại hạ Q01 xuống `WARN` sẽ cho công bố doanh thu không khớp ledger. Lô tích hợp được công bố sau khi cách ly 107 lần nhận (`results/quarantine.jsonl`), Gold có 1.630 hàng, 358.429.000 VND trong 42 nhóm. Gold so theo nhóm (cutoff, ngày, region, currency) vì tổng lô có thể che lệch bù trừ giữa các nhóm; ở ca hold, nhóm NORTH có 2 hàng/460.000 VND ở Silver nhưng 3 hàng/700.000 VND ở ứng viên, và `order_diffs` chỉ ra O-1042 là 240.000 ở Silver so với 480.000 ở ứng viên (đếm lặp replay), nên con trỏ giữ `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Lần nhận `orders:0:816` (`raw_ref` = `order_events.jsonl#L817`, code `ACCURACY_MISMATCH`) là đơn O-00141, `source_seq` 2, `status` `paid`, `amount_vnd` 261.500. Giá trị này qua Q04: là số nguyên, không âm, status thuộc miền hợp lệ. Nhưng `payments_ledger.csv` dòng 291 ghi `O-00141,2,261000`, lệch 500 VND, nên Q01 bắt. Validity chỉ kiểm hình dạng và miền giá trị của chính bản ghi; một số tiền sai nhưng hợp lệ về kiểu sẽ lọt nếu không so với nguồn độc lập. Hệ thật cần đối chứng với sổ cái thanh toán (cổng thanh toán hoặc ngân hàng, theo khóa `order_id` + `source_seq`) cho accuracy, và snapshot trạng thái của hệ nguồn tại cùng cutoff cho consistency (Q02).

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

`results/ci/results.xml` có 3 testcase, 2 failure. `minor_rename` là `BREAKING_REQUIRES_MAJOR` vì đổi tên tạo hai thay đổi BREAKING (REMOVE `status`, ADD bắt buộc `order_status`) mà version chỉ tăng minor 1.4.0 → 1.5.0; fixture `SKIPPED`. `major_unapproved` là `MISSING_CONSUMER_APPROVAL` vì lên 2.0.0 nhưng registry phê duyệt ở base rỗng; fixture `SKIPPED`. `major_approved` là `MIGRATION_VERIFIED / PASS`: đủ phê duyệt khớp `to_version` và SHA-256 của candidate, migration alias `status → order_status` khớp, fixture đạt. Đề xuất phát hành 2.0.0, giữ song song `status` và `order_status` trong một chu kỳ chuyển đổi (ví dụ 30 ngày) để ba consumer chuyển dần, rồi bỏ `status`. Người duyệt là ba consumer `approval_required` (`revenue_dashboard`, `cancel_training_set`, `orders_agent`). Dòng RACI cho thay đổi hợp đồng: `orders_owner` A, `orders_steward` R, `platform_custodian` R, `privacy_officer` C, consumers C.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run `normalize_orders` trong ca deck có `runId` `7924f02e-8cad-5692-bb04-7b3993fccb16`, gồm START rồi COMPLETE, input `bronze.order_events` mang facet version `delta:14`. Đường từ nguồn là `source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status`. Ca deck quan sát 2/3 cạnh kỳ vọng: thiếu cạnh `source.orders → bronze.order_events` vì không có sự kiện ingest, nên từ nguồn chỉ kết luận được `POSSIBLE_IMPACT`, còn từ Bronze tới view là `CONFIRMED_IMPACT`. Như vậy biết chắc thay đổi ở Bronze ảnh hưởng view, nhưng chưa chứng minh được thay đổi ở nguồn đi qua đường này. Cần cặp START/COMPLETE của job `ingest_orders` có facet `columnLineage`; ca full bổ sung sự kiện đó và đạt 3/3, đổi đường từ nguồn thành `CONFIRMED_IMPACT`.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` (`agent_north`, đọc `orders_agent`, vùng NORTH) được `ALLOW_REGION`, chạy 1 truy vấn có tham số vùng lấy từ registry và trả 1 hàng O-1042 với `masked_email` `n***@orders.invalid` và ghi chú `Gọi [PHONE] trước khi giao.`. `req-03` (cùng principal nhưng tự khai vùng SOUTH) bị `REGION_DENIED`, 0 lượt SQL, 0 hàng; cả 8 request có đúng 8 dòng audit kèm mã lý do. Detector span đạt precision 1,0 và recall 1,0 trên 78 span công khai (`errors` rỗng), nên không quan sát thấy báo nhầm hay bỏ sót; tuy vậy nó chỉ nhận ba mẫu định dạng, ví dụ họ tên hay địa chỉ trong ghi chú sẽ không được nhận. Khi detector bỏ sót, nhãn `restricted` trong hợp đồng cho `full_name`, `email`, `phone`, `national_id` vẫn giữ các cột đó ngoài projection của view. Theo Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7 và 11, họ tên, điện thoại, số định danh và thông tin liên kết được (`customer_id`, email đã che) cần bảo vệ; view đáp ứng nguyên tắc đúng mục đích, phạm vi của Luật 91/2025/QH15 Điều 3 khoản 2–4 bằng cách thu hẹp cột và vùng, nhưng mã đơn và email đã che vẫn có thể hỗ trợ liên kết. Đề xuất giữ quarantine 30 ngày phục vụ đối soát và phát lại, xóa sớm hơn khi hết mục đích theo Luật 91/2025/QH15 Điều 14 khoản 1, 3; ngoại lệ lưu giữ bắt buộc cần ghi lý do và người có thẩm quyền, và cách đếm ngày cần hỏi bộ phận pháp chế.
