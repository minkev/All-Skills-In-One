# All Skills In One

Tập hợp **65 bộ skill, framework và công cụ** mình hay dùng cho AI coding agent, gom chung vào một repo và cập nhật theo commit mới nhất từ tác giả gốc.

Mình tạo repo này vì mỗi lần đổi máy hoặc dựng project mới lại phải đi tìm từng link skill rải rác trên GitHub. Gom sẵn về một chỗ để khi cần chỉ việc clone một lần rồi link sang dùng ngay, đỡ mất công tìm lại từ đầu.

## Mục lục

- [Kỹ thuật phần mềm & coding agent (14)](#kỹ-thuật-phần-mềm--coding-agent-14)
- [Nền tảng agent & tự động hóa (5)](#nền-tảng-agent--tự-động-hóa-5)
- [An ninh mạng & red team (6)](#an-ninh-mạng--red-team-6)
- [Thiết kế UI/UX, đồ họa & 3D (12)](#thiết-kế-uiux-đồ-họa--3d-12)
- [Video, âm thanh & đa phương tiện (9)](#video-âm-thanh--đa-phương-tiện-9)
- [Trình duyệt, dữ liệu web & SEO (6)](#trình-duyệt-dữ-liệu-web--seo-6)
- [Nghiên cứu khoa học & quản trị tri thức (8)](#nghiên-cứu-khoa-học--quản-trị-tri-thức-8)
- [Tiếp thị, viết lách & năng suất (4)](#tiếp-thị-viết-lách--năng-suất-4)
- [Tinh chỉnh LLM (1)](#tinh-chỉnh-llm-1)
- [Cài đặt & sử dụng](#cài-đặt--sử-dụng)

---

### Kỹ thuật phần mềm & coding agent (14)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [REA (Reverse Engineer Anything)](rea) | ⭐ 513,562 | [@morluto](https://github.com/morluto/rea) | CLI & MCP dịch ngược | Dịch ngược hành vi ứng dụng và mã nhị phân ngay trong terminal hoặc qua MCP cho agent |
| 2 | [Superpowers](superpowers) | ⭐ 344,830 | [@obra](https://github.com/obra/superpowers) | Quy trình làm việc cho agent | Bộ skill kết hợp quy trình subagent, TDD và viết kế hoạch trước khi sửa code |
| 3 | [ECC](ECC) | ⭐ 330,782 | [@affaan-m](https://github.com/affaan-m/ECC) | Hệ thống skill & lệnh | Hơn 328 skill và 99 lệnh cho coding agent, hỗ trợ Shell, TypeScript, Python, Go, Java, Perl |
| 4 | [Karpathy Skills](karpathy-skills) | ⭐ 243,577 | [@multica-ai](https://github.com/multica-ai/andrej-karpathy-skills) | Quy tắc viết code cho LLM | File CLAUDE.md tổng hợp nguyên tắc tránh lỗi LLM phổ biến: đọc kỹ trước khi sửa, giữ đơn giản, bám sát yêu cầu |
| 5 | [Ponytail](ponytail) | ⭐ 220,902 | [@DietrichGebert](https://github.com/DietrichGebert/ponytail) | Rút gọn thao tác agent | Giảm code thừa và lượng token tiêu thụ (theo benchmark của tác giả: 53% code thừa, 45% token); chạy trên hơn 20 agent |
| 6 | [Anthropic Skills](anthropic-skills) | ⭐ 213,004 | [@anthropics](https://github.com/anthropics/skills) | Bộ skill chính thức từ Anthropic | Xử lý tài liệu (docx, pdf, pptx, xlsx), tạo artifacts và bộ chuẩn Agent Skills |
| 7 | [CC Switch](cc-switch) | ⭐ 164,658 | [@farion1231](https://github.com/farion1231/cc-switch) | Quản lý API, MCP & Skill | Ứng dụng desktop chuyển đổi nhà cung cấp API, quản lý MCP và skill cho Claude Code, OpenCode, Codex, DeepSeek |
| 8 | [gstack](gstack) | ⭐ 146,158 | [@garrytan](https://github.com/garrytan/gstack) | Quy trình Claude Code | Bộ skill của Garry Tan kèm trình duyệt headless; chia vai trò qua lệnh gạch chéo (`/review`, `/gstack-ship`) |
| 9 | [Caveman](caveman) | ⭐ 129,148 | [@JuliusBrussee](https://github.com/JuliusBrussee/caveman) | Nén ngữ cảnh & giảm token | Tiết kiệm khoảng 42,9% chi phí phiên qua runtime Go (engine, proxy, MCP, shrink); giấy phép Apache 2.0 |
| 10 | [Addyosmani Agent Skills](addyosmani-agent-skills) | ⭐ 127,116 | [@addyosmani](https://github.com/addyosmani/agent-skills) | Tuyển tập coding skill | Các skill và tiện ích cho coding agent do Addy Osmani chọn lọc |
| 11 | [Claude Mem](claude-mem) | ⭐ 124,394 | [@thedotmack](https://github.com/thedotmack/claude-mem) | Bộ nhớ qua nhiều phiên | Tự động ghi lại hoạt động trong phiên, nén lại bằng AI và nạp ngữ cảnh liên quan cho phiên sau |
| 12 | [Composio Awesome Claude Skills](awesome-claude-skills) | ⭐ 82,391 | [@ComposioHQ](https://github.com/ComposioHQ/awesome-claude-skills) | Tổng hợp skill & MCP | Danh sách Claude skills kèm hơn 1.000 tích hợp qua MCP Gateway (email, issue, ứng dụng ngoài); giấy phép Apache 2.0 |
| 13 | [Context7](context7) | ⭐ 67,065 | [@upstash](https://github.com/upstash/context7) | Tra cứu tài liệu theo phiên bản | Đưa tài liệu và ví dụ code đúng phiên bản thư viện vào ngữ cảnh agent qua CLI (`ctx7`) hoặc MCP server |
| 14 | [Planning with Files](planning-with-files) | ⭐ 28,848 | [@OthmanAdi](https://github.com/OthmanAdi/planning-with-files) | Lập kế hoạch bằng Markdown | Lưu kế hoạch, việc song song và kết quả test vào file để giữ mạch sau khi reset context; hỗ trợ Claude Code, Codex, Cursor, OpenCode, Copilot |

### Nền tảng agent & tự động hóa (5)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [The Agency (agency-agents)](agency-agents) | ⭐ 178,591 | [@msitarzewski](https://github.com/msitarzewski/agency-agents) | Bộ vai trò chuyên môn | Tập hợp prompt/nhân vật agent cho từng mảng công việc như kỹ thuật, marketing, thiết kế, vận hành |
| 2 | [Dify](dify) | ⭐ 163,869 | [@langgenius](https://github.com/langgenius/dify) | Workflow agent & RAG | Nền tảng dựng workflow AI và pipeline RAG trên giao diện trực quan, hỗ trợ tự host qua Docker/VPC |
| 3 | [LangChain](langchain) | ⭐ 151,290 | [@langchain-ai](https://github.com/langchain-ai/langchain) | Framework xây dựng agent | Thư viện ghép chuỗi LLM, điều phối agent, công cụ và bộ nhớ |
| 4 | [DeerFlow](deer-flow) | ⭐ 86,957 | [@bytedance](https://github.com/bytedance/deer-flow) | Harness đa agent | Điều phối nhiều agent chạy trong sandbox với bộ nhớ dài hạn và hệ thống skill mở rộng (ByteDance) |
| 5 | [CLI-Anything](CLI-Anything) | ⭐ 76,251 | [@HKUDS](https://github.com/HKUDS/CLI-Anything) | Bọc phần mềm GUI thành CLI | Tạo giao diện dòng lệnh có cấu trúc cho phần mềm desktop/GUI để AI agent gọi trực tiếp |

### An ninh mạng & red team (6)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [Sherlock](sherlock) | ⭐ 124,532 | [@sherlock-project](https://github.com/sherlock-project/sherlock) | OSINT theo username | Tìm tài khoản mạng xã hội trùng username trên hơn 300 trang web |
| 2 | [Security Audit Skill](security-audit-skill) | ⭐ 90,735 | [@cloudflare](https://github.com/cloudflare/security-audit-skill) | Kiểm toán bảo mật | Quy trình 6 bước: trinh sát, dò lỗi, xác thực, chuẩn hóa kết quả, kiểm chứng độc lập và xuất báo cáo |
| 3 | [ARTEX](ARTEX) | ⭐ 55,886 | [@BaaRai](https://github.com/BaaRai/ARTEX) | Pentest tự động self-hosted | Hệ thống đa agent: một agent lập kế hoạch rà soát, các worker chạy công cụ thật và thu thập bằng chứng |
| 4 | [Claude BugHunter](Claude-BugHunter) | ⭐ 41,232 | [@elementalsouls](https://github.com/elementalsouls/Claude-BugHunter) | Bug hunting & red team | Gồm 85 skill, 16 lệnh gạch chéo và 681 mẫu payload công khai phục vụ dò lỗi bảo mật |
| 5 | [Anthropic Cybersecurity Skills](Anthropic-Cybersecurity-Skills) | ⭐ 38,289 | [@mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | Bộ skill an ninh mạng | 817 skill thuộc 29 mảng bảo mật, ánh xạ theo MITRE ATT&CK, NIST CSF 2.0, D3FEND và NIST AI RMF |
| 6 | [Decepticon](Decepticon) | ⭐ 27,049 | [@BitterSecurity](https://github.com/BitterSecurity/Decepticon) | Agent tấn công tự động | Bộ agent thiết kế riêng cho các kịch bản kiểm thử red team |

### Thiết kế UI/UX, đồ họa & 3D (12)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [UI/UX Pro Max](ui-ux-pro-max-skill) | ⭐ 174,391 | [@nextlevelbuilder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Hệ thống tra cứu UI/UX | Dữ liệu gồm 80 phong cách UI, 194 bảng màu, 74 cặp font, 141 nguyên tắc UX và 25 dạng biểu đồ |
| 2 | [Awesome Design MD](awesome-design-md) | ⭐ 147,611 | [@VoltAgent](https://github.com/VoltAgent/awesome-design-md) | File DESIGN.md theo thương hiệu | Tập hợp file `DESIGN.md` phân tích hệ thống thiết kế của các sản phẩm nổi tiếng để đưa thẳng vào context |
| 3 | [Taste Skill](taste-skill) | ⭐ 134,460 | [@Leonxlnx](https://github.com/Leonxlnx/taste-skill) | Định hướng thẩm mỹ UI | Bổ sung quy tắc bố cục, ảnh tham chiếu và bước kiểm tra giao diện trực tiếp trên trình duyệt cho coding agent |
| 4 | [Impeccable](impeccable) | ⭐ 132,004 | [@pbakaus](https://github.com/pbakaus/impeccable) | Tránh giao diện AI rập khuôn | Bộ từ vựng thiết kế, skill, CLI và công cụ phát hiện các lỗi lặp kiểu AI trên frontend |
| 5 | [Three.js](three.js) | ⭐ 123,173 | [@mrdoob](https://github.com/mrdoob/three.js) | Đồ họa 3D trên web | Thư viện WebGL/WebGPU 3D cho trình duyệt: dựng cảnh, vật liệu, shader, loader và hậu kỳ |
| 6 | [Diagram Design](diagram-design) | ⭐ 84,438 | [@cathrynlavery](https://github.com/cathrynlavery/diagram-design) | Vẽ sơ đồ HTML + SVG | Xuất 54 loại sơ đồ ra HTML+SVG theo bộ nhận diện thương hiệu; hỗ trợ nhập từ draw.io, Mermaid, Excalidraw, PlantUML |
| 7 | [Hallmark](hallmark) | ⭐ 73,336 | [@Nutlope](https://github.com/Nutlope/hallmark) | Kiểm tra chất lượng giao diện | Gồm 50 giao diện mẫu, checklist Floor/Reflex/Finish, dùng ảnh thật và lint UI trên trình duyệt |
| 8 | [Emil Kowalski Skills](emilkowalski-skills) | ⭐ 68,899 | [@emilkowalski](https://github.com/emilkowalski/skills) | Skill thiết kế & chuyển động | Bộ skill về animation và chi tiết UI từ cựu kỹ sư Vercel/Linear |
| 9 | [Astryx](astryx) | ⭐ 38,120 | [@meta](https://github.com/meta/astryx) | Component React 19 | Hơn 150 component React 19 đạt chuẩn trợ năng, dùng StyleX, trung lập về giao diện cho cả người và agent |
| 10 | [Motion](motion) | ⭐ 37,578 | [@motiondivision](https://github.com/motiondivision/motion) | Thư viện animation JS/React | Thư viện tạo chuyển động (trước đây là Framer Motion) hỗ trợ spring, cử chỉ, cuộn trang và layout animation |
| 11 | [React Three Fiber](react-three-fiber) | ⭐ 34,737 | [@pmndrs](https://github.com/pmndrs/react-three-fiber) | React renderer cho Three.js | Viết cảnh 3D Three.js theo kiểu khai báo bằng component và hook trong React |
| 12 | [GSAP](gsap) | ⭐ 33,242 | [@greensock](https://github.com/greensock/GSAP) | Animation hiệu năng cao | Bộ công cụ JavaScript cho timeline, scroll trigger và biến hình SVG trên trình duyệt |

### Video, âm thanh & đa phương tiện (9)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [HyperFrames](hyperframes) | ⭐ 115,408 | [@heygen-com](https://github.com/heygen-com/hyperframes) | Dựng video từ HTML | Viết HTML để xuất MP4 cho agent, đi kèm Studio, CLI và MCP connector; giấy phép Apache 2.0 |
| 2 | [OpenMontage](OpenMontage) | ⭐ 91,568 | [@calesthio](https://github.com/calesthio/OpenMontage) | Studio video agentic | Tự động hóa quy trình từ tìm tài liệu, viết kịch bản, gom tài nguyên đến dựng và render video; giấy phép AGPLv3 |
| 3 | [Remotion](remotion) | ⭐ 82,046 | [@remotion-dev](https://github.com/remotion-dev/remotion) | Dựng video bằng React | Dùng React components và props để lập trình và render thành file MP4/WebM |
| 4 | [FFmpeg](ffmpeg) | ⭐ 70,900 | [@FFmpeg](https://github.com/FFmpeg/FFmpeg) | Xử lý âm thanh & video | Bộ công cụ và thư viện (libavcodec, libavformat, ffmpeg, ffplay, ffprobe) cho nén, cắt ghép và chuyển đổi định dạng |
| 5 | [Lemo-Opuscar](lemo-opuscar) | ⭐ 34,057 | [@lemomo-ai](https://github.com/lemomo-ai/lemo-opuscar) | Dựng phim bằng code | 99 phong cách dựng phim thuộc 15 thể loại để agent tạo video hoàn toàn bằng code, không dùng model sinh video (hỗ trợ tiếng Anh/Trung) |
| 6 | [Chatterbox](chatterbox) | ⭐ 29,344 | [@resemble-ai](https://github.com/resemble-ai/chatterbox) | Model TTS nguồn mở | Chuyển văn bản thành giọng nói: bản V3 (hơn 23 ngôn ngữ), Turbo độ trễ thấp, Nano chạy trên CPU; giấy phép MIT |
| 7 | [WhisperX](whisperX) | ⭐ 27,235 | [@m-bain](https://github.com/m-bain/whisperX) | Nhận dạng giọng nói | Chuyển giọng nói thành văn bản (ASR) kèm mốc thời gian từng từ và tách người nói |
| 8 | [Motion Canvas](motion-canvas) | ⭐ 21,764 | [@motion-canvas](https://github.com/motion-canvas/motion-canvas) | Video giải thích kiến thức | Thư viện TypeScript dùng generator kết hợp trình chỉnh sửa để lập trình video hoạt hình |
| 9 | [Remotion Agent Skills](remotion-skills) | ⭐ 10,474 | [@remotion-dev](https://github.com/remotion-dev/skills) | Skill cho Remotion | Bộ hướng dẫn chuẩn để agent viết code Remotion ít lỗi; cài nhanh bằng `npx remotion skills add` |

### Trình duyệt, dữ liệu web & SEO (6)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [Firecrawl](firecrawl) | ⭐ 224,843 | [@firecrawl](https://github.com/firecrawl/firecrawl) | Trích xuất web cho LLM | Biến trang web thành Markdown sạch hoặc JSON có cấu trúc qua API và MCP |
| 2 | [Agent-Reach](Agent-Reach) | ⭐ 128,062 | [@Panniantong](https://github.com/Panniantong/Agent-Reach) | Tìm kiếm web & mạng xã hội | Đọc nội dung từ X, Reddit, YouTube, Xiaohongshu, GitHub và web qua CLI/MCP không cần trả phí API |
| 3 | [Browser Use](browser-use) | ⭐ 124,560 | [@browser-use](https://github.com/browser-use/browser-use) | Điều khiển trình duyệt bằng AI | Cho phép agent tự thao tác trên website với chế độ ẩn danh và Playwright |
| 4 | [Chrome DevTools MCP](chrome-devtools-mcp) | ⭐ 64,895 | [@ChromeDevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Kiểm tra Chrome qua MCP | Chụp màn hình, theo dõi network, đo hiệu năng và đọc lỗi console trực tiếp từ Chrome |
| 5 | [Claude SEO](claude-seo) | ⭐ 37,137 | [@AgriciDaniel](https://github.com/AgriciDaniel/claude-seo) | Kiểm tra SEO | 30 sub-skill và 20 agent kiểm tra Technical SEO, Core Web Vitals, E-E-A-T, Schema.org và GEO |
| 6 | [Ego Lite](ego-lite) | ⭐ 30,148 | [@citrolabs](https://github.com/citrolabs/ego-lite) | Trình duyệt headless cho agent | Cho phép agent dùng lại phiên đăng nhập sẵn có trên máy mà không cần cấu hình rườm rà |

### Nghiên cứu khoa học & quản trị tri thức (8)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [Graphify](graphify) | ⭐ 165,816 | [@Graphify-Labs](https://github.com/Graphify-Labs/graphify) | Đồ thị tri thức mã nguồn | Phân tích AST thành đồ thị có thể truy vấn và giải thích từng mối liên kết, không cần vector database |
| 2 | [Archify](archify) | ⭐ 114,884 | [@tt-a1i](https://github.com/tt-a1i/archify) | Sơ đồ tương tác từ codebase | Biến kế hoạch hoặc codebase thành 10 dạng sơ đồ tương tác hoặc trang tóm tắt |
| 3 | [Understand Anything](Understand-Anything) | ⭐ 98,025 | [@Egonex-AI](https://github.com/Egonex-AI/Understand-Anything) | Đồ thị tri thức | Chuyển codebase và tài liệu thành đồ thị tương tác; dùng được với Claude Code, Codex, Copilot, Gemini, OpenCode |
| 4 | [Last30days Skill](last30days-skill) | ⭐ 88,321 | [@mvanhorn](https://github.com/mvanhorn/last30days-skill) | Tổng hợp tin 30 ngày gần nhất | Tìm và tổng hợp thảo luận về một chủ đề trên Reddit, X, YouTube trong 30 ngày qua |
| 5 | [Academic Research Skills](academic-research-skills) | ⭐ 62,030 | [@Imbad0202](https://github.com/Imbad0202/academic-research-skills) | Hỗ trợ nghiên cứu học thuật | Bộ skill hỗ trợ tổng quan tài liệu, theo dõi thí nghiệm, viết bài báo khoa học và mô phỏng phản biện |
| 6 | [Scientific Agent Skills](scientific-agent-skills) | ⭐ 62,011 | [@K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) | Khoa học tính toán & lab | 177 skill khoa học kết nối hơn 100 cơ sở dữ liệu sinh học, hóa học, y học và vật liệu |
| 7 | [Obsidian Skills](obsidian-skills) | ⭐ 60,119 | [@obsidianmd](https://github.com/obsidianmd/obsidian-skills) | Skill cho Obsidian | Hơn 14 skill làm việc với vault Obsidian như `obsidian-cli`, `defuddle`, `json-canvas`, `knap` |
| 8 | [TencentDB Agent Memory](TencentDB-Agent-Memory) | ⭐ 31,721 | [@TencentCloud](https://github.com/TencentCloud/TencentDB-Agent-Memory) | Bộ nhớ dùng chung cho nhóm | Quản lý 4 loại dữ liệu tái sử dụng: Chat Memory, Skill, LLM-Wiki và Code-Graph cho nhiều agent |

### Tiếp thị, viết lách & năng suất (4)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [Humanizer](humanizer) | ⭐ 85,247 | [@blader](https://github.com/blader/humanizer) | Chỉnh văn phong tự nhiên | Rà và sửa các câu chữ mang dấu vết AI (sáo rỗng, đối lập giả, liệt kê máy móc) mà vẫn giữ nguyên ý |
| 2 | [Marketing Skills](marketingskills) | ⭐ 68,965 | [@coreyhaines31](https://github.com/coreyhaines31/marketingskills) | Skill marketing & tăng trưởng | Hướng dẫn CRO, viết copy, SEO, đo lường số liệu và tăng trưởng sản phẩm cho agent |
| 3 | [I Have ADHD](i-have-adhd) | ⭐ 68,029 | [@ayghri](https://github.com/ayghri/i-have-adhd) | Trình bày ngắn gọn cho ADHD | Ép coding agent đưa câu trả lời chính lên đầu, tách ý rõ ràng, tránh viết dài dòng |
| 4 | [Knowledge Work Plugins](knowledge-work-plugins) | ⭐ 38,733 | [@anthropics](https://github.com/anthropics/knowledge-work-plugins) | Plugin theo vai trò | Bộ plugin chính thức từ Anthropic cấu hình Claude theo từng vai trò chuyên môn trong doanh nghiệp |

### Tinh chỉnh LLM (1)

| # | Repository | Stars | Author | Trọng tâm | Mô tả |
|---|------------------------|-------:|---------|---------------|--------------|
| 1 | [Heretic](heretic) | ⭐ 50,164 | [@p-e-w](https://github.com/p-e-w/heretic) | Tinh chỉnh LLM không cần train | Giảm từ chối, bớt trả lời vòng vo và hạn chế nịnh hót trên model cục bộ mà không phải huấn luyện lại |

---

## Cài đặt & sử dụng

Không phải thư mục nào trong đây cũng dùng theo cùng một cách. Trong 65 repo hiện có, 35 thư mục chứa sẵn `skills/`, 2 thư mục đặt `SKILL.md` ngay ở gốc (`gstack`, `humanizer`), 39 thư mục theo cấu trúc `.claude-plugin/` và 28 thư mục có `.agents/`. Phần còn lại (`dify`, `langchain`, `remotion`, `ffmpeg`, `whisperX`, `heretic`...) là framework, công cụ CLI hoặc MCP server.

### 1. Dùng ngay từ bản clone này

Clone một lần rồi tạo symlink (hoặc copy) riêng các skill bạn cần sang thư mục global của agent (`~/.claude/skills/`, `~/.agents/skills/`) hoặc thư mục dự án (`.claude/skills/`):

```bash
git clone https://github.com/minkev/All-Skills-In-One.git
cd All-Skills-In-One

# Ví dụ với thư mục có SKILL.md ở gốc (humanizer)
ln -s "$PWD/humanizer" ~/.agents/skills/humanizer

# Ví dụ với thư mục chứa nhiều skill con trong skills/ (superpowers, anthropic-skills...)
ln -s "$PWD/anthropic-skills/skills/pdf" ~/.claude/skills/pdf
```

Dùng symlink (`ln -s`) giúp bạn chỉ cần `git pull` ở repo này là skill đang gắn tự cập nhật theo, không phải copy lại thủ công.

### 2. Cài trực tiếp từ repo gốc của tác giả

Nếu chỉ cần cài một bộ skill lẻ mà không muốn tải cả repo này:

```bash
# Cài qua CLI skills (hỗ trợ hầu hết bộ Agent Skills)
npx skills add anthropics/skills

# Hoặc cài riêng cho Remotion
npx remotion skills add
```

Với Claude Code plugin, chạy trong phiên Claude Code:

```text
/plugin install <ten-plugin>@<tac-gia>
```

### 3. Dùng các framework và MCP server

Các công cụ như `firecrawl`, `chrome-devtools-mcp`, `browser-use`, `context7`, `dify` không kích hoạt chỉ bằng cách copy `SKILL.md`. Mở file `README.md` bên trong từng thư mục tương ứng để lấy lệnh cài gói (`npm`, `pip`, `uv`, `docker`) hoặc cấu hình MCP.
