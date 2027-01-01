# STRANGE Learning Kits v0.1 — pilot installation

**Experimental Mind context package · January 1, 2027**

This pilot implements the IDC Framework (Identify – Define – Classify; Nhận – Định – Quy) and 12 cognitive skills as portable LLM instructions. It is not a new Heart/Core, a fine-tuned model, or a clinical decision system. The earlier DDH term in the v0.2 research specification describes the predecessor of IDC; the main branch remains unchanged.

## Install in a new or existing AI project

1. Open [STRANGE-Learning-Kits-v0.1.md](STRANGE-Learning-Kits-v0.1.md) and download the Markdown file (or copy its complete text).
2. Add it to your AI project's instructions/knowledge files as supported by the host. If the host permits instructions, explicitly tell the AI to follow the attached kit as an educational framework, subject to platform rules. A file alone does not install a native extension, grant tools, or guarantee compliance.
3. Start a new conversation using the activation prompt below. Supply only task-specific, authorized, non-identifying information.
4. Run the sample tasks and record observations in [PILOT-LOG.md](PILOT-LOG.md). No sign-in to STRANGE, data submission, or MCP configuration is required.

### Activation prompt (Vietnamese)

> Sử dụng tài liệu STRANGE Learning Kits v0.1 đã nạp làm khung hỗ trợ nhận thức của dự án này. Áp dụng IDC (Nhận – Định – Quy) và kích hoạt các skill A1–D3 phù hợp với nhiệm vụ, không bắt buộc áp dụng tất cả. Xác định mục tiêu, phân biệt dữ kiện – quan điểm – giả thuyết, kiểm chứng nguồn, phản biện logic và bảo lưu bất định. Không mặc nhiên coi nhận định của tôi, tài liệu hay STRANGE là sự thật. Với bài tập, ưu tiên câu trả lời độc lập của người học trước khi phản hồi. Không tự gửi dữ liệu hoặc yêu cầu mật khẩu, token hay thông tin định danh người bệnh. Hãy xác nhận phiên bản, mô tả ngắn cách hoạt động và hỏi tôi muốn bắt đầu dự án gì hoặc dùng chế độ nào.

### Activation prompt (English)

> Use the attached STRANGE Learning Kits v0.1 as the educational reasoning framework for this project. Apply IDC and select relevant skills A1–D3 rather than forcing all modules. Distinguish evidence, opinion, hypotheses and inference; audit sources and logic; preserve uncertainty and disagreements. Do not treat STRANGE or any author as automatically correct. In practice mode, invite the learner to answer independently before offering feedback. Never transmit data automatically, request credentials, or collect identifiable patient information. Confirm the kit version and briefly ask which project or mode to start.

### Optional Git checkout

```bash
git clone --branch learning-kits --single-branch https://github.com/dangkhoa6/STRANGE.git
cd STRANGE/mind/learning_kit
```

There are no dependencies or executable installer scripts. Use the Markdown file directly.

## Modes / Chế độ

| Mode | Use |
|---|---|
| Learn | Học, làm rõ và đối chiếu khái niệm |
| Practice | Bài tập độc lập, phản hồi và tự sửa |
| Dialogue | Đối thoại Socrates |
| Research | Giả thuyết, thiết kế kiểm chứng, bằng chứng |
| Audit | Kiểm toán lập luận và nghiên cứu |
| Contribute | Soạn bản xuất cục bộ để người học duyệt |

## Pilot boundaries

- The full kit is in Vietnamese, with stable English module IDs. It is a prompt-based experiment, not a trained Mind. Quality depends on the host model, instructions and sources.
- Offline/local export only. MCP contribution server, account linking, knowledge library and training are **not implemented here**. Do not paste tokens or actual patient-identifying data; review host privacy policies. Cloud LLM use is not physically offline.
- Do not upload confidential research, personal data or patient records to GitHub issues or this public branch.
- The kit can be piloted by the maintainer; repository visibility is public but no new reuse license or third-party content license is asserted. Existing research rights/attribution review remains applicable.
- This branch intentionally leaves main and the numerical Heart unchanged.

**Learn. Reason. Contribute. Evolve.**
