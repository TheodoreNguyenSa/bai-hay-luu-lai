# Bài hay lưu lại

Tuyển tập các repo và công cụ hay về AI agent, coding agent và công cụ cho developer. Mỗi mục chỉ nêu repo/link chính thức và công dụng.

## 1. ARTEMIS — AI agent điều khiển điện thoại Android
- Repo: https://github.com/google/artemis
- Công dụng: điều khiển điện thoại Android thật hoặc emulator như người dùng — mở app, bấm, gõ, kiểm tra kết quả, chuyển app, thu thập screenshot và Logcat. Chạy qua web, CLI, Python và MCP cho các coding agent phổ biến. Cần máy Android bật USB debugging hoặc emulator, Python 3.12+ và API key model đa phương thức.

## 2. Browsentic — AI dùng luôn trình duyệt thật đã đăng nhập
- Repo: https://github.com/imshaikot/browsentic
- Công dụng: điều khiển trình duyệt thật đã đăng nhập (Chrome, Edge, Brave, Arc, Firefox) qua extension + Bridge local, dùng luôn session đã login thay vì profile trắng. Chạy bằng agent CLI đã có, không cần API key riêng, với 52 page tool: điều hướng, đọc file, upload/download, giọng nói, chỉ tay vào màn hình.

## 3. Maximizing Value from Claude Code — hướng dẫn của Anthropic
- Link: https://anthropic.ondemand.goldcast.io/on-demand/5ca27c0b-2eab-45d5-bded-b18e6a2f0d7c
- Công dụng: hướng dẫn dùng Claude Code sao cho rẻ và hiệu quả hơn — token, cấu trúc request, mô hình giá, cache optimization, chọn model, tối ưu context, cấu hình effort, sub-agent và cài đặt cho admin.

## 4. Chorus — gom Claude Code, Codex, Antigravity vào một cửa sổ
- Link: https://chorus-cli.web.app/
- Công dụng: chạy trực tiếp 3 CLI gốc `claude`, `codex`, `agy` trong một cửa sổ, giữ nguyên slash command, plugin, MCP, file CLAUDE.md/AGENTS.md và login + gói riêng của từng CLI. Bộ nhớ chung qua Chorus MCP server, handoff 1 click giữa các agent, approvals gom về 1 inbox, 1 thư viện skill chung link vào mọi agent. Chạy trên macOS Apple silicon và Linux; Windows chỉ qua WSL.

## 5. GoodAIList — các repo AI nổi bật
Nguồn: bảng GoodAIList của Chip Huyen, cập nhật hàng ngày.

### 5.1 morluto/rea — Reverse Engineer Anything
- Repo: https://github.com/morluto/rea
- Công dụng: MCP server + CLI cho coding agent dùng các tool reverse engineering sẵn có (Ghidra, IDA Pro, Hopper, JADX cho Android, Binwalk/Unblob cho firmware), trả về pseudocode, module graph, execution trace kèm evidence và giới hạn. Chỉ dùng cho nghiên cứu hợp pháp, giáo dục, tương thích và phân tích phần mềm mình sở hữu.

### 5.2 Gathin23/cleanyourtv — dọn Android TV
- Repo: https://github.com/Gathin23/cleanyourtv
- Công dụng: debloat Android TV / Google TV qua Wi-Fi bằng ADB, không root, chỉ `pm disable-user` (không uninstall, khôi phục được bằng restore script), kèm launcher nhẹ kiểu Apple TV.

### 5.3 Zagitta/gpu-unlock — mở khóa FP/BF16 cho Nvidia dòng 3000
- Repo: https://github.com/Zagitta/gpu-unlock
- Công dụng: Linux kernel module, chạy trước khi driver Nvidia bind, mở tốc độ issue FP/BF16 FMA lên mức card chuyên nghiệp cho chip GA102/GA103/GA104/GA106 (3060 12GB → 3090 Ti). Không cần flash vBIOS, không patch driver.

### 5.4 debpalash/VoiceStudio — thay ElevenLabs, chạy local, clone giọng
- Repo: https://github.com/debpalash/VoiceStudio
- Công dụng: app desktop Electron + Python backend, clone giọng, design giọng, dictation, transcription, audiobook, local API + MCP cho agent. Engine mặc định OmniVoice.

### 5.5 Nutlope/hallmark — skill chống "AI slop" khi thiết kế
- Repo: https://github.com/Nutlope/hallmark
- Công dụng: skill cho Claude Code, Codex, Cursor, OpenCode — chọn theme từ catalog, chạy linter trong trình duyệt thật để soi các dấu hiệu "nhìn là biết AI làm", rồi reviewer ở context mới chốt lần cuối.

### 5.6 cloudflare/security-audit-skill — audit bảo mật nhiều giai đoạn
- Repo: https://github.com/cloudflare/security-audit-skill
- Công dụng: skill biến coding agent thành auditor, chạy 6 phase với adversarial validation — agent kiểm tra finding không phải agent tìm ra finding đó. Bao phủ web/auth, client, cloud/deploy, supply chain/CI, RPC/messaging, data isolation, native/mobile, và AI/LLM (prompt injection, agent tools).

### 5.7 AgriciDaniel/claude-seo — skill SEO cho Claude Code
- Repo: https://github.com/AgriciDaniel/claude-seo
- Công dụng: plugin Claude Code, 26 sub-skill + 19 sub-agent, 34 command — audit SEO kỹ thuật, E-E-A-T, schema, GEO/AEO, local SEO, backlink, keyword cluster, llms.txt, WebMCP.

## 6. Tongyi-MAI/OpenGCUA — stack mở cho computer-use agent
- Repo: https://github.com/Tongyi-MAI/OpenGCUA
- Paper: https://arxiv.org/abs/2610.22200
- Công dụng: stack mở cho generalist computer-use agent — agent tự chọn cách quan sát và hành động: đọc accessibility tree, gọi API của app, chạy shell, hoặc viết chương trình Python gộp GUI + shell + API trong một lần chạy (có vòng lặp, rẽ nhánh, kết quả trung gian). Kèm ví dụ tích hợp OSWorld, evaluation trajectories của 8 model frontier, harness macOS real-device và Cross-Device SDK.

## 7. StykAnimate — app animation người que miễn phí, open source GPL-3.0
- Web: https://app.stykanimate.com
- Tải: https://stykanimate.com
- Source: https://github.com/filippocalippo/stykanimate-app
- Công dụng: app animation người que cho Windows, Linux và trình duyệt, successor hiện đại của Pivot Animator, mở được file Pivot (.piv, .stk) và Stick Nodes. Pose figure bằng IK tay/chân, timeline Simple và Advanced (layers, folders, keys, easing), camera follow, particle effects, motion paths, onion skins. Export MP4 (preset YouTube/Shorts/TikTok), WebM trong suốt, GIF, APNG và frames. Chạy hoàn toàn local.

## 8. Agency Agents — cả công ty AI trong 1 repo
- Repo: https://github.com/msitarzewski/agency-agents
- Công dụng: mỗi agent là 1 file Markdown (tên, mô tả, vai trò, tính cách, workflow, deliverable, success metrics), tổ chức theo division: Engineering, Design, Marketing, Sales, Product, Finance, Game Development, Security, Support, Healthcare, GIS, AR/VR và nhiều division khác. Cài đúng team mình cần vào Claude Code, Cursor, Copilot, Codex, Gemini CLI, Antigravity, OpenCode... qua script install hoặc app desktop.

## 9. Agent-Reach ("mắt") + Browser MCP ("tay") cho AI agent
- Agent-Reach: https://github.com/Panniantong/Agent-Reach
- Công dụng của Agent-Reach: CLI chỉ đọc, cho agent đọc và tìm trên X, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu, LinkedIn... mà không cần API trả phí, mỗi platform có danh sách tool ưu tiên + dự phòng tự đổi khi hỏng. Chỉ đọc, không đăng, không comment, không like.
- Công dụng của Browser MCP: điều khiển trình duyệt thật để làm mọi thao tác web — linh hoạt hơn Agent-Reach nhưng chậm hơn và tốn token hơn. Lưu ý: có nhiều project cùng tên Browser MCP, phải xác định đúng extension ID / repo trước khi dùng và chỉ thử trên profile phụ.

## 10. Anatomy — skill Claude Code vẽ "máy giải thích khái niệm" bằng hình isometric tương tác
- Repo: https://github.com/wheresryan22/anatomy
- Công dụng: agent skill cho Claude Code (cũng chạy Antigravity, OpenCode, Codex, MiniMax Code) — hỏi 1 khái niệm kỹ thuật, nó "phát minh" 1 vật thể vật lý mà cách hoạt động của vật đó chính là khái niệm (ví dụ cache thành ổ khóa pin-tumbler). Output là SVG isometric chi tiết trong card có tiêu đề + hint + live readout, tương tác bằng chuột/bàn phím, xuất được standalone HTML, file .svg độc lập hoặc component React/Next.js. Chỉ vẽ máy móc, dụng cụ, đồ nội thất — không vẽ người, không vẽ bản đồ chính xác, không phải thư viện chart.

## 11. Impeccable — "từ vựng thiết kế" chống AI slop cho coding agent
- Repo: https://github.com/pbakaus/impeccable
- Công dụng: skill thiết kế cho AI coding agent với 24 lệnh dùng chung 1 từ vựng với AI (`init` ghi PRODUCT.md, rồi `audit`, `critique`, `polish`, `bolder`, `quieter`, `distill`...) cộng 62 rule detector xác định chạy local không cần LLM hay API key, bắt các lỗi như gradient tím, bounce easing, dark glow, line quá dài, touch target nhỏ. Hook design chạy detector mỗi khi lưu file UI, Live Mode thử biến thể visual trực tiếp trong trình duyệt cho project local.

## 12. Nextcloud Server — cloud tự host, mã nguồn mở
- Repo: https://github.com/nextcloud/server
- Công dụng: lưu trữ file, contacts, calendars trên server do mình chọn thay vì cloud thương mại, đồng bộ dữ liệu giữa các thiết bị, chia sẻ và cộng tác với người khác, mở rộng bằng hàng trăm app (Calendar, Contacts, Mail, Video Chat...). Bảo mật bằng cơ chế mã hóa và xác thực 2 yếu tố.

## 13. Stock Market Signal Automation — tự động hoá tín hiệu swing-trade
- Repo: https://github.com/cporter202/stock-market-signal-automation
- Công dụng: hướng dẫn + ví dụ phía người dùng cho hệ thống tín hiệu cổ phiếu KamdenAI — nhận signal event qua signed webhook, kiểm chứng chữ ký, rồi đẩy vào dashboard, alerts, Google Sheets, Discord và AI agent của riêng mình. Kèm ví dụ receiver Node/Python, Discord formatter, AI prompt builder, risk sizing calculator và dashboard xem trước. Lưu ý: engine chọn tín hiệu không nằm trong repo (repo chỉ có guide và ví dụ), các ví dụ dùng mã và giá giả lập, và hệ thống không đặt lệnh tại broker — người dùng tự thực thi.

## 14. Logo Design Skill — quy trình thiết kế logo đóng gói thành agent skill
- Repo: https://github.com/kaankiziltug/logo-design-skill
- Công dụng: biến Claude, Gemini CLI, Codex và các agent hỗ trợ Agent Skills thành designer nhận diện có kỷ luật — từ brief, nghiên cứu, lên 8–12 ý tưởng, dựng 3 concept bằng SVG, kiểm tra (audit, test 16 px, 1 màu, trên kệ đối thủ), tới điểm dừng để người dùng chọn hướng rồi mới làm bộ kit (màu, lockups, board trình bày, favicon/app-icon, guidelines). Kèm thư viện tham chiếu 1.400+ logo SVG có thật (để học cấu trúc và tránh trùng lặp, không sao chép) và bộ tool Python không cần dependency để audit SVG, làm test sheet, board trình bày, render PNG và export bộ favicon/app-icon/web-manifest.

## 15. Bộ 18 repo làm video bằng code — chia 6 "phòng ban"
### Phòng 01 — Teacher (dạy agent)
- https://github.com/remotion-dev/skills — Công dụng: Agent Skills chính thức của Remotion, dạy coding agent best practices làm video bằng Remotion (tạo project, viết markup, render, phụ đề, bản đồ, SaaS).
- https://github.com/greensock/gsap-skills — Công dụng: Agent Skills chính thức của GSAP, dạy coding agent dùng GSAP đúng cách (core animation, timeline, ScrollTrigger, plugin, hiệu năng).
### Phòng 02 — Artist (hình ảnh)
- https://github.com/svg/svgo — Công dụng: tối ưu file SVG, giảm dung lượng và dọn metadata không cần thiết.
- https://github.com/vercel/satori — Công dụng: chuyển HTML/CSS thành SVG (rồi sang PNG), dùng để tạo hình ảnh và thumbnail theo dữ liệu.
### Phòng 03 — Animation (chuyển động)
- https://github.com/greensock/GSAP — Công dụng: thư viện animation JavaScript chính, timeline và easing, đóng vai "nhạc trưởng" cho chuyển động.
- https://github.com/juliangarnier/anime — Công dụng: animation engine JavaScript nhẹ, mạnh cho vẽ SVG và hiệu ứng nét vẽ.
- https://github.com/motiondivision/motion — Công dụng: thư viện animation cho React (trước đây là Framer Motion), tương tác và gesture cho UI.
- https://github.com/LottieFiles/dotlottie-web — Công dụng: player chính thức để phát animation Lottie và dotLottie trên web.
### Phòng 04 — Editing Room (dựng phim)
- https://github.com/remotion-dev/remotion — Công dụng: framework làm video bằng React, render ra MP4, là "editor" chính.
- https://github.com/motion-canvas/motion-canvas — Công dụng: làm video giảng dạy / explainer bằng code TypeScript.
### Phòng 05 — 3D Filming (quay 3D)
- https://github.com/mrdoob/three.js — Công dụng: thư viện 3D WebGL nền tảng để dựng cảnh 3D.
- https://github.com/pmndrs/react-three-fiber — Công dụng: renderer React cho Three.js, dựng cảnh 3D bằng component.
- https://github.com/pmndrs/drei — Công dụng: bộ helper cho React Three Fiber (camera, controls, lights, environment...).
- https://github.com/dimforge/rapier.js — Công dụng: engine vật lý cho cảnh 3D (bản JavaScript của Rapier).
- https://github.com/pmndrs/postprocessing — Công dụng: hiệu ứng hậu kỳ cho Three.js / React Three Fiber (bloom, depth of field, vignette...).
### Phòng 06 — Sound & Post (âm thanh + hậu kỳ)
- https://github.com/goldfire/howler.js — Công dụng: thư viện âm thanh cho web, phát và điều khiển audio, hỗ trợ spatial audio.
- https://github.com/Vanilagy/mediabunny — Công dụng: thư viện xử lý multimedia ngay trong trình duyệt (đọc, ghi, đóng gói MP4/WebM...).
- https://github.com/FFmpeg/FFmpeg — Công dụng: encode và chuyển đổi video/audio, bước xuất file cuối cùng.

## 16. FULL ROADMAP AI AGENT (Từ A–Z) — lộ trình học AI Agent cho người mới
- https://docs.google.com/document/d/18WVsWb3I6v_5RGTnkmbbXjMIn7PsSE8CQ7KxkNo2H08/edit?usp=sharing — Công dụng: tài liệu tổng hợp lộ trình học AI Agent gồm 8 video nhập môn và chuyên sâu, 10 repo GitHub thực hành, 5 tài liệu hướng dẫn chính hãng (Google, Anthropic, OpenAI), 7 cuốn sách và 4 bài nghiên cứu nền tảng (ReAct, Generative Agents, Toolformer, Chain-of-Thought).

## 17. video-use — skill mã nguồn mở cho coding agent tự dựng video từ footage thô
- https://github.com/browser-use/video-use — Công dụng: skill cho Claude Code / Codex tự dựng video từ footage thô: cắt từ thừa và khoảng lặng, chỉnh màu, đốt phụ đề theo từng từ, tạo animation overlay (HyperFrames / Remotion / Manim), tự kiểm tra bản render ở từng điểm cắt rồi mới giao final.mp4.

## 18. DigitalPlat FreeDomain — đăng ký tên miền phụ miễn phí cho project cá nhân
- https://github.com/DigitalPlatDev/FreeDomain — Công dụng: đăng ký miễn phí các tên miền phụ (.DPDNS.ORG, .US.KG, .QZZ.IO, .XX.KG, .QD.JE) tại dash.domain.digitalplat.org, gắn nameserver tuỳ chỉnh để dùng cho website/project cá nhân, kèm tài liệu học DNS.

## 19. srt-whiteboard-animation — skill biến phụ đề SRT thành video vẽ tay whiteboard
- https://github.com/geeklee/srt-whiteboard-animation — Công dụng: Agent Skill biến file phụ đề SRT thành video hoạt hình vẽ tay trên nền giấy be: tự chia cảnh theo phụ đề, vẽ nét mực trước rồi tô màu theo đúng thứ tự lời kể, xuất MP4 — hướng làm video giải thích/kể chuyện miễn phí thay cho các tool whiteboard trả phí.

## 20. HyperFrames — framework của HeyGen: viết video bằng HTML rồi xuất MP4
- https://github.com/heygen-com/hyperframes — Công dụng: framework mã nguồn mở biến HTML/CSS/animation thành video MP4 xác định (cùng input cho cùng output), kèm 7 skill cho Claude Code / Codex / Cursor và khoảng 450 khối dựng sẵn (chuyển cảnh, phụ đề, biểu đồ, bản đồ...), hợp cho video sản phẩm, video số liệu và phụ đề Reel sản xuất hàng loạt bằng agent.

## 21. knowledge-comic-vi — skill kể kiến thức bằng truyện tranh tiếng Việt
- https://cachdungai.blog/ai-agent-skills/knowledge-comic-vi#skill-guide — Công dụng: skill giúp agent phát triển một chủ đề kiến thức thành truyện tranh ngắn: xây nhân vật, tình huống, lời thoại tự nhiên và nội dung từng khung tranh (panel-by-panel) kèm prompt tạo hình, đồng thời giữ rõ trọng tâm và giới hạn của kiến thức gốc.

## 22. automate-faceless-content — khoá học tự động hoá video faceless cho mạng xã hội
- https://github.com/cporter202/automate-faceless-content — Công dụng: khoá học 11 module và bộ hướng dẫn tự động hoá video faceless (ý tưởng → kịch bản → video → lên lịch đăng) cho YouTube, TikTok, Facebook, Instagram; nội dung xoay quanh nền tảng ViralWave Studio, kèm hướng dẫn chọn niche, kiếm tiền và workflow theo từng nền tảng.

## 23. Lightpanda — trình duyệt headless viết bằng Zig cho AI agent và automation
- Repo: https://github.com/lightpanda-io/browser
- Công dụng: trình duyệt headless xây mới từ đầu bằng Zig (không phải fork Chromium, không có engine render đồ hoạ) cho AI agent, automation và scraping — chạy JavaScript bằng V8, nhẹ và nhanh hơn Headless Chrome nhiều lần theo benchmark của dự án. Điều khiển qua CDP (Puppeteer/Playwright), WebDriver BiDi, MCP server native và agent mode xuất PandaScript chạy lại không cần LLM. Có bản binary Linux/macOS, Docker và build từ source bằng Zig 0.17.0 với V8 prebuilt; Windows dùng qua WSL2. Không dùng cho screenshot/kiểm tra giao diện vì không render đồ hoạ.

## 24. lemo-opuscar — hộp 66 phong cách phim bằng code cho Claude Code
- https://github.com/lemomo-ai/lemo-opuscar — Công dụng: plugin/skill cho Claude Code gồm 66 phong cách phim dựng hoàn toàn bằng code (màu nước, ukiyo-e, pixel game, hoạt hình retro, whiteboard, phấn bảng...); gõ một câu mô tả câu chuyện, agent tự đạo diễn, vẽ từng khung hình bằng canvas/WebGL, phối nhạc và lồng tiếng thuyết minh, xuất thành phim ngắn — không dùng model tạo video, không dùng footage có sẵn.

## 25. BillionMail — mail server + email marketing tự host, mã nguồn mở
- https://github.com/aaPanel/BillionMail — Công dụng: bộ mail server tự host trọn gói (Postfix + Dovecot + Rspamd + RoundCube WebMail) kiêm nền tảng newsletter/email marketing: quản lý contact/list/tag, template, analytics open/click, gửi không giới hạn theo hạ tầng của mình — thay hướng thuê dịch vụ email marketing đóng theo tháng.

## 26. Bộ 3 repo cho pipeline phân tích giao dịch qua đêm — World Monitor + Kronos + TradingAgents
- https://github.com/koala73/worldmonitor — Công dụng: dashboard tình báo toàn cầu thời gian thực (tin tức, địa chính trị, năng lượng, thị trường), có bản terminal `npx worldmonitor`, SDK Python và MCP server để agent đọc dữ kiện.
- https://github.com/shiyu-coder/Kronos — Công dụng: mô hình nền tảng mã nguồn mở đầu tiên cho dữ liệu nến tài chính, huấn luyện trên dữ liệu hơn 45 sàn giao dịch, dự báo xác suất nhiều đường giá có thể xảy ra.
- https://github.com/TauricResearch/TradingAgents — Công dụng: framework giao dịch đa agent mô phỏng một công ty trading: đội analyst, phe bull/bear tranh luận, trader và đội quản trị rủi ro cùng ra quyết định.

## 27. AI Content Studio Playbook — xây studio content trong Claude bằng 6 skill
- Link: https://ainativelab.org/qua-tang/ai-content-studio-playbook
- Công dụng: playbook PDF miễn phí của AI Native Lab hướng dẫn ghép 6 khối thành một dây chuyền sản xuất content chạy lại được trong Claude: Deep Research (research có nguồn, phản biện và phần chưa chắc), Competitive Ads Extractor và Content Research Writer (skill cộng đồng trong ComposioHQ/awesome-claude-skills, tìm pattern quảng cáo đối thủ và biến research thành angle/draft), Voice DNA (đóng gói giọng thương hiệu của chính mình từ 5–10 mẫu viết thật thành skill riêng), ElevenLabs (biến script đã duyệt thành voice) và Remotion (dựng video bằng code qua Agent Skills chính thức). Workflow đi theo IDEA → RESEARCH → ANGLE → SCRIPT → VOICE → VIDEO với checkpoint để người chọn angle, duyệt outline và duyệt script cuối, kèm master prompt, prompt pack 6 prompt, project mẫu, thử thách setup 30 phút và checklist 10 ô; có 3 tầng từ Claude web cho người mới tới Claude Code + Remotion + ElevenLabs gần tự động.

## 28. motionmaxxing — skill nâng video AI từ "phẳng" lên chuẩn motion designer bằng số đo khung hình
- https://github.com/Tejashmakwana/motionmaxxing — Công dụng: agent skill cho Claude Code chuyên làm phim ra mắt sản phẩm, promo, brand sting và chữ động: chụp bản sắc thương hiệu từ website, dựng phim bằng typography/vector render local từ HTML, với quy tắc chuyển động đo khung hình từ 53 khoảnh khắc motion chuyên nghiệp và các cổng kiểm tra tự động bằng script (khung chết, end card, "page chrome") trước khi giao.

## 29. lanshu-create-ai-presenter-video — skill sản xuất video người dẫn AI và explainer có kiểm chứng
- https://github.com/cclank/lanshu-create-ai-presenter-video — Công dụng: agent skill không phụ thuộc nền tảng hay nhà cung cấp, biến kịch bản + 1 ảnh chân dung được uỷ quyền thành video người dẫn số có lipsync, phụ đề và đồ hoạ chuyển động; hoặc dựng explainer không người dẫn theo 12 phong cách diễn cảnh. Quy trình khoá timeline theo audio, 8 trạng thái sản xuất tính từ bằng chứng trên đĩa, kiểm tra giải mã và âm lượng trước khi giao.

## 30. Zed Student — Zed Pro miễn phí 12 tháng cho sinh viên đại học đang theo học
- Link: https://zed.dev/education
- Công dụng: sinh viên đang theo học tại một trường đại học được công nhận, từ 18 tuổi trở lên, được dùng toàn bộ tính năng Zed Pro miễn phí 12 tháng: $10/tháng token credit cho AI, Edit Predictions không giới hạn và cộng tác thời gian thực trong editor. Xác minh bằng tài khoản GitHub trên 30 ngày và email trường đại học của chính mình. Plan không gồm Claude Fable, Claude Opus và các model GPT Pro.

## 31. claude-animation-skills — 6 skill làm animation cho reel ngay trong Claude Code
- https://github.com/artemnovitckii/claude-animation-skills — Công dụng: bộ 6 skill cho Claude Code tự dựng animation dọc 1080x1920 không cần footage: explainer hoạt hình 3D kiểu "what if", explainer người que, line art tối giản đen trắng, tuyến đường bản đồ 3D, exploded view 3D và biểu đồ đường tự vẽ kèm số đếm. Render local bằng HyperFrames/three.js/GSAP, giọng Kokoro miễn phí chạy trên máy kèm căn chữ theo từng từ.

## 32. agent-desktop — cho AI điều khiển máy tính qua cây accessibility thay vì đoán pixel
- https://github.com/vercel-labs/agent-desktop — Công dụng: CLI của Vercel Labs (viết bằng Rust) cho AI agent nhìn và thao tác ứng dụng desktop trên macOS, Windows và Linux qua cây accessibility của hệ điều hành: chụp snapshot dạng JSON với ref cho từng phần tử, bấm/gõ theo ref, giao diện đổi thì báo STALE_REF để chụp lại — không đoán toạ độ từ screenshot, chạy nền không giành chuột và focus.

## 33. Kronos + Day Trader — dự báo nhiều đường giá + khung kỷ luật giao dịch trong Claude Code
- https://github.com/shiyu-coder/Kronos — Công dụng: mô hình nền tảng mã nguồn mở cho dữ liệu nến tài chính của nhóm nghiên cứu Tsinghua (paper được nhận tại AAAI 2026), huấn luyện trên hơn 12 tỉ nến từ 45 sàn; biến nến OHLCV thành token và dự báo các nến tiếp theo theo xác suất, có các bản mini/small/base mở trên Hugging Face.
- https://github.com/Jakeschincariol/day-trader-skill — Công dụng: bộ 11 Claude skill cho day trading cổ phiếu Mỹ (quét setup, tin tức, canh điểm vào, đặt stop/target trước khi vào lệnh, replay 10.000 phiên mô phỏng, size vị thế theo mức lỗ tối đa, kiểm tra rủi ro, đặt lệnh paper mặc định và chỉ gửi lệnh sau khi người dùng đồng ý). Ghép hai repo: dùng nhiều đường giá mẫu của Kronos để ước lượng khả năng chạm target trước stop, rồi mới quyết định giao dịch giấy.

## 34. Bộ 9 repo mã nguồn mở thay thế 9 phần mềm trả phí — video AI, giọng nói, SEO, ghi chú, chính tả, dự án, đặt lịch, hỗ trợ khách hàng, quay màn hình
- https://github.com/wide-trace/open-higgsfield — Công dụng: studio web thay Higgsfield để sinh ảnh và video AI: 1 ô prompt, 38 model (8 ảnh, 30 video), mỗi model dùng bộ cài đặt riêng, gallery lưu mọi lần sinh; chạy bằng key Higgsfield của chính mình.
- https://github.com/debpalash/VoiceStudio — Công dụng: app desktop chạy local thay ElevenLabs: clone giọng, thiết kế giọng, lồng tiếng video, đọc chính tả, phiên âm và làm audiobook; engine mặc định OmniVoice.
- https://github.com/every-app/open-seo — Công dụng: công cụ SEO mã nguồn mở thay Semrush/Ahrefs: nghiên cứu từ khoá, theo dõi thứ hạng, phân tích backlink và đối thủ, audit site, đo độ hiển thị trên AI search; tự host bằng Docker/Cloudflare hoặc dùng bản hosted, có MCP server cho agent.
- https://github.com/AppFlowy-IO/AppFlowy — Công dụng: bản thay Notion mã nguồn mở: ghi chú, tài liệu, wiki và cơ sở dữ liệu, tự host được, có app desktop và iOS/Android.
- https://github.com/OpenWhispr/openwhispr — Công dụng: app đọc chính tả mã nguồn mở thay Wispr Flow: bấm hotkey nói thành chữ trong mọi ứng dụng, chạy offline bằng model Whisper/Parakeet trên máy hoặc dùng API key cloud của mình; kèm ghi âm và chép lời cuộc họp.
- https://github.com/opf/openproject — Công dụng: phần mềm quản lý dự án mã nguồn mở thay Asana/Jira: bảng agile, biểu đồ Gantt, roadmap, theo dõi issue, thời gian và ngân sách; bản Community tự host miễn phí.
- https://github.com/calcom/cal.diy — Công dụng: nền tảng đặt lịch mã nguồn mở thay Calendly (bản cộng đồng của Cal.com, giấy phép MIT): trang đặt lịch, loại sự kiện, tích hợp lịch và video call, tự host trên hạ tầng của mình.
- https://github.com/chatwoot/chatwoot — Công dụng: nền tảng hỗ trợ khách hàng mã nguồn mở thay Intercom/Zendesk: hộp thư chung đa kênh (live chat web, email, Facebook, Instagram, WhatsApp, Telegram...), cổng help center và AI agent trả lời tự động, tự host được.
- https://github.com/CapSoftware/Cap — Công dụng: app quay màn hình mã nguồn mở thay Loom: quay màn hình/camera/mic, chế độ Instant có link chia sẻ ngay hoặc Studio quay local rồi biên tập, tự host được và gắn được kho lưu trữ S3 của riêng mình.

## 35. Uplika — MCP server cho AI agent đăng bài lên mạng xã hội
- Link: https://uplika.com/en/integrations/claude
- Công dụng: hosted MCP server và REST API để AI agent đăng bài lên các tài khoản mạng xã hội đã kết nối (Instagram, Threads, YouTube, Facebook, Bluesky, Telegram, Discord, Pinterest, X, TikTok, Ghost, WordPress) qua API chính thức của từng nền tảng, kèm hẹn giờ đăng, trả lời comment và đọc số liệu hiệu quả bài. Kết nối bằng cách thêm địa chỉ MCP `https://api.uplika.com/mcp` làm custom connector trong Claude, ChatGPT, Codex, Claude Code và các client hỗ trợ HTTP MCP, xác thực bằng OAuth — không cần dán API key. Đang beta miễn phí; gói Free gồm 1 workspace và 20 bài/tháng.

## 36. Flow Kit — agent mã nguồn mở tự động hoá Google Flow làm video YouTube từ ý tưởng tới đăng tải
- https://github.com/crisng95/flowkit — Công dụng: hệ thống mã nguồn mở tự động hoá Google Flow bằng Chrome extension + agent Python: từ câu chuyện tự tách nhân vật/địa điểm/đạo cụ, tạo ảnh tham chiếu giữ nhân vật nhất quán giữa các cảnh, sinh ảnh cảnh và clip video 8 giây, lồng thuyết minh TTS, ghép thành video hoàn chỉnh, làm thumbnail và tải lên YouTube kèm metadata; điều khiển bằng bộ skill cho Claude Code / Codex / Gemini CLI.

## 37. Bộ 10 dự án giáo dục mã nguồn mở — phòng thí nghiệm ảo 3D, sổ lỗi sai AI, đồ thị tri thức, bài giảng tương tác, học từ vựng IELTS
- https://wedulab.com/?lang=en — Công dụng: nền tảng phòng thí nghiệm ảo tương tác chạy trên trình duyệt cho cấp 2–3 với 47 lab 3D/hoạt ảnh về vật lý, địa lý, sinh học, hóa học, toán, lịch sử và tin học; miễn phí, không cần tài khoản.
- https://github.com/smithjohn78390/tongjiang-lab — Công dụng: 54 bài khoa học 3D tương tác cho cấp 3 (lý, hóa, sinh, địa), mỗi bài là một file HTML tự chứa chạy được offline; dùng trực tuyến tại lab.tongjiang.app, có bản Việt hóa tại lab-sml.vercel.app.
- https://github.com/margrop/wrong-notebook — Công dụng: sổ lỗi sai thông minh tự host: chụp ảnh bài làm sai, AI nhận diện đề, giải bài, phân loại kiến thức, tạo bài tương tự và đề in, theo dõi mức nắm vững để lên lịch ôn tập.
- https://github.com/xiaoyang111222/cn-math-taxonomy — Công dụng: đồ thị tri thức phổ thông (toán, tiếng Anh, vật lý và các môn khác) kèm câu hỏi chẩn đoán truy ngược phần kiến thức bị hổng; dùng trực tuyến tại math.pansgo.com.
- https://iamtechartist.com/dinosaurs-to-birds/ — Công dụng: khóa sinh học 3D gồm 6 bài tương tác về quá trình tiến hóa từ khủng long sang chim, theo chương trình GCSE.
- https://iamtechartist.com/breathing-and-respiration/ — Công dụng: bài học 3D tương tác về hệ hô hấp: theo một hơi oxy từ phổi tới máu, tim và tế bào, có thao tác thực hành ở mỗi chặng.
- https://iamtechartist.com/every-joule/ — Công dụng: giáo trình vật lý 3D gồm 10 bài về năng lượng: động năng, thế năng, công suất, hiệu suất và bảo toàn năng lượng.
- https://github.com/ywEdAi/teachable-figures — Công dụng: Agent Skill cho Claude Code/Codex giúp tạo hình giảng dạy tương tác 2D/3D theo vòng dự đoán, thao tác và giải thích; xem demo tại ywedai.github.io/teachable-figures.
- Sael (tác giả chưa công bố link) — Công dụng: dùng hoạt ảnh tương tác để minh họa những gì diễn ra sau khi gửi tin nhắn cho AI, như token hóa, tính toán GPU và sinh câu trả lời.
- https://github.com/designfuchen/word-atlas — Công dụng: ứng dụng học 7.298 từ IELTS cốt lõi có minh họa, ví dụ và phát âm Anh/Mỹ, ôn tập theo FSRS; miễn phí, mã nguồn mở, không cần đăng ký.

## 38. Stickman Video Director — skill AI biến kịch bản thành video người que
- Repo: https://github.com/kaomei/stickman-video-director
- Công dụng: Agent Skill (MIT) cho Codex/Claude Code/Cursor: biến chủ đề hoặc kịch bản thành video hoạt hình người que cho kênh YouTube faceless — chế độ Director (skill lên storyboard + prompt từng cảnh để sinh clip bằng Google Flow/Runway/Kling rồi tự dựng) và chế độ Autopilot (agent tự ghép hình minh họa, thuyết minh, phụ đề, hiệu ứng thành video hoàn chỉnh); 10 phong cách hình ảnh.

## 39. OpenMausBot (MausBot) — đội bot AI mã nguồn mở dùng lại subscription sẵn có
- Repo: https://github.com/milind-soni/OpenMausBot
- Công dụng: app chat mã nguồn mở (Apache-2.0) thay hướng Grok Bot: mỗi bot là một agent thật có model, máy tính và ứng dụng kết nối riêng, chạy local trên các CLI `claude`, `codex`, `grok` đã cài và đăng nhập trên máy của mình — dùng lại subscription Claude / ChatGPT / Grok sẵn có, không cần mua thêm gói agent riêng, dữ liệu nằm trên máy mình. Chọn model theo từng bot và đổi giữa cuộc trò chuyện, nối thêm Cursor / Kimi / OpenCode / Qwen, mọi CLI nói ACP hoặc endpoint tương thích OpenAI/Anthropic (như DeepSeek, OpenRouter qua API key), 500+ ứng dụng qua Composio, thẻ duyệt Allow/Deny trước khi bot chạy lệnh, và đường Import để mang bot từ Grok Bot sang (tên, hướng dẫn, skill, routine, trí nhớ). Có bản macOS, Windows và Ubuntu; bản chạy khi tắt máy (Cloud) là dịch vụ trả phí riêng.

## 40. Build Your Own X — danh sách hướng dẫn tự xây lại các công nghệ nổi tiếng từ đầu
- Repo: https://github.com/codecrafters-io/build-your-own-x
- Công dụng: Tuyển chọn 350+ hướng dẫn từng bước (CC0) để học lập trình bằng cách tự làm lại các công nghệ quen thuộc — 29 nhóm gồm Database, Docker, Emulator, Game, Git, Neural Network, hệ điều hành, ngôn ngữ lập trình, trình duyệt web, web server...; phù hợp để tra cứu khi muốn hiểu một công nghệ tới tận gốc.

## 41. Prompt "~/steal" — scout qua đêm tìm business nhỏ có doanh thu đã kiểm chứng trên TrustMRR
- https://trustmrr.com/api/ai/discovery — Công dụng: endpoint JSON sống của TrustMRR (database startup nối API chỉ-đọc của Stripe/LemonSqueezy/Paddle... để xác minh doanh thu, không tự khai) gồm 25 startup mới thêm + 25 startup tăng trưởng nhanh nhất, mỗi mục có doanh thu 30 ngày/MRR/tổng, payment provider và cờ stealthMode; dùng làm đầu vào cho workflow 3 agent Claude Code chạy nối tiếp trong đêm (quét → kiểm chứng chéo với mục Revenue trên trang `.md` của từng startup → viết "steal sheet" 1 trang cho winner cao nhất: nhu cầu bằng lời của người mua, offer + giá, kênh bán, 3 góc twist theo kỹ năng của mình), chấm theo số ngày có doanh thu, tăng trưởng và độ vừa ngách, kèm mục "why this could fail" để loại doanh thu dồn 1 ngày / 1 khách.
- https://code.claude.com/docs/en/desktop-scheduled-tasks — Công dụng: tính năng scheduled task local của Claude Code Desktop mà workflow trên dựa vào — task chỉ chạy khi app đang mở và máy đang thức, có tuỳ chọn Keep computer awake (đóng nắp laptop vẫn ngủ).

## 42. Open Generative AI — studio mã nguồn mở sinh ảnh, video và lip-sync
- Repo: https://github.com/Anil-matcha/Open-Generative-AI
- Công dụng: App studio (MIT, desktop + web tự host) gom nhiều model sinh ảnh, video, lip-sync và nhạc vào một giao diện kiểu Higgsfield; các model cloud chạy qua cổng API Muapi (trả theo lượt sinh), một số model mở nhỏ chạy local được trên máy có GPU.

## 43. Text-to-CAD — AI viết code Python sinh mô hình 3D, mạch in và bản vẽ kỹ thuật
- Repo: https://github.com/earthtojake/text-to-cad
- Công dụng: Plugin + skills + MCP server (MIT) cho Claude Code/Cursor/Copilot/VS Code: biến câu lệnh thành mô hình cơ khí viết bằng Python (build123d/OpenCASCADE), xuất STEP/STL/3MF/GLB, vẽ PCB KiCad có kiểm ERC/DRC, phân tích ứng suất bằng CalculiX, xuất bản vẽ PDF và chuẩn bị file in 3D hoặc cắt laser.

## 44. ApkStart — chạy app Android trên Windows như app native
- Repo: https://github.com/RoutineMiku/apkstart
- Công dụng: Công cụ mã nguồn mở (MIT) cho Windows 10/11 x64: nhấp đúp file APK là tự cài và tạo icon Desktop + Start Menu, mỗi app chạy trong một cửa sổ riêng có thể tìm bằng Windows Search, chia sẻ file hai chiều với Windows qua thư mục ApkStartShared. Bên dưới vẫn dùng runtime Android tự host (Android Emulator + ảnh hệ thống Android 14), không phải app Windows native — bản cài đặt đầy đủ khoảng 1,3 GB.

## 45. OpenBar — app biểu đồ native thay TradingView, Pine Script và backtest
- Repo: https://github.com/margbug01/OpenBar
- Công dụng: App desktop mã nguồn mở (MIT, Go) cho Windows/macOS/Linux để xem biểu đồ crypto, forex, futures và cổ phiếu mà không cần đăng nhập hay API key: 41 layout đa khung, 38 indicator/strategy có sẵn, Pine Script v5/v6 kèm backtest, Bar Replay với paper trading, cảnh báo giá chạy nền, watchlist screener và cầu nối đọc dữ liệu từ MetaTrader 5 trên cùng máy. Dữ liệu một số thị trường qua nguồn công khai nên có độ trễ; khóa API sàn nếu nhập được lưu trên máy ở dạng plaintext nên chỉ nên dùng chart/paper.
