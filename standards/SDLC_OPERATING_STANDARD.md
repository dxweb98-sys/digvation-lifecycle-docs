# Standar Operasional SDLC & Dynamic AI Development Team

**Versi:** 0.2 — Disetujui Product Owner pada 20 Desember 2026  
**Tanggal:** 15 Desember 2026  
**Cakupan:** Digvation Lifecycle dan project software lain, baik aplikasi baru maupun aplikasi yang sudah berjalan.  
**Status:** Usulan standar kerja; belum mengubah governance canonical, repository, konfigurasi, atau sistem orchestration yang sedang digunakan.  
**Independensi:** Berlaku tanpa bergantung pada tools, model, provider AI, jumlah akun, IDE, terminal, tracker, atau platform deployment tertentu.

## Ringkasan eksekutif

Product Owner (PO) menyampaikan tujuan dalam bahasa sehari-hari. Lead menerjemahkannya menjadi pemahaman kebutuhan sistem. Setelah pemahaman tersebut disetujui, Project Manager menyusun rencana, acceptance criteria, sprint dan task. UI/UX Designer membuat desain sesuai scope yang disetujui; PO melakukan review visual. PM merekonsiliasi desain final dengan requirement, lalu meminta konfirmasi sebelum Architect menentukan solusi teknis. Engineer mengimplementasikan secara bertahap, QA memvalidasi tiap increment, dan PO melakukan manual UAT. PM memperbarui tracker berdasarkan hasil yang benar-benar diterima, mengoordinasikan release readiness, dan menyerahkan kebutuhan operasional kepada DevSecOps & Release Engineer. Deployment hanya dilakukan setelah izin yang relevan dan approval release.

Seluruh role dapat dijalankan oleh satu agent secara berurutan atau beberapa agent secara dinamis. Tidak ada role permanen yang terikat akun. Agent harus terus menuntaskan tanggung jawab yang diotorisasi, bukan berhenti setelah memberikan saran atau laporan progres. Ia baru boleh melepaskan assignment setelah hasil lengkap diterima atau terjadi kondisi berhenti yang sah dan terdokumentasi. Approval manusia, independensi QA, keamanan dan batas otorisasi tidak boleh dilewati demi otomatisasi.

## 1. Tujuan, prinsip dan batas standar

### 1.1 Hasil yang ingin dicapai

- PO cukup menentukan tujuan, meninjau output dan memberikan keputusan penting. Tidak perlu mengatur komunikasi antar-agent satu per satu.
- Requirement, acceptance criteria (AC), desain, arsitektur, implementasi, hasil QA dan release dapat ditelusuri pada work unit yang sama.
- Agent aktif hanya sesuai kebutuhan. Role, provider, akun, session dan jumlah agent bisa diganti tanpa mengulang pekerjaan yang sudah diterima.
- Delivery dilakukan per task, fitur atau increment yang dapat diverifikasi, bukan satu paket besar yang baru diuji di akhir sprint.
- Aplikasi existing dijaga agar perubahan tidak merusak fungsi lama, data, kompatibilitas, atau operasi bisnis. Project baru memiliki baseline, setup dan release plan yang sesuai kebutuhan.
- Jika workflow, agent atau platform tidak sesuai, pekerjaan dapat dihentikan, diambil alih manusia, dilanjutkan agent lain, atau dibatalkan secara terkendali tanpa kehilangan source code dan keputusan yang diperlukan.

### 1.2 Prinsip yang tidak dapat dikompromikan

1. **Product Owner memegang keputusan produk dan approval.** Lead mengoordinasikan, bukan menggantikan PO.
2. **Account ≠ provider ≠ agent/session ≠ role ≠ assignment ≠ authorization.** Tidak ada role yang ditetapkan permanen oleh nama akun atau tab.
3. **Acceptance criteria sebelum implementasi; visual approval sebelum implementasi perubahan UI; technical contract sebelum coding yang bergantung padanya.**
4. **Completion-driven execution.** Agent menuntaskan pekerjaan yang telah disetujui dan tidak berhenti karena baru selesai membaca, membuat rencana, atau menulis status progres.
5. **Least privilege dan secure by design.** Role tidak memberikan akses sistem. Pembatasan teknis tetap berlaku; tidak ada cara memintas sandbox, policy, izin atau approval.
6. **Evidence before claims.** Status berhasil hanya berdasarkan artefak, hasil pengujian dan bukti yang dapat diverifikasi, bukan keyakinan agent.
7. **Satu sumber kebenaran untuk setiap jenis informasi.** Requirement dan AC, design revision, technical decision, source revision, test evidence dan approval berada di lokasi otoritatif yang ditentukan project. Tracker merupakan representasi status delivery, bukan pengganti bukti.
8. **Minimal overhead.** Gunakan kontrak, skill dan dokumentasi yang sudah ada. Jangan menduplikasi governance, membuat layanan baru, memperluas scope, atau membuat artefak tambahan tanpa manfaat yang jelas.

### 1.3 Hubungan dengan governance project

Standar ini merupakan baseline lintas project. Pada Digvation Lifecycle, baca dokumen root, canonical standards, scope domain, accepted decisions, instruksi repository dan release baseline yang relevan. Kewenangan, gates, naming dan bukti canonical tetap berlaku. Perubahan tanggung jawab atau gate dalam standar ini adalah usulan yang harus diselaraskan melalui proses approval existing, bukan perubahan otomatis.

Pada project lain, ikuti baseline ini bersama kontrak project tersebut. Bila project belum memiliki aturan, Lead dan PM menyusun profil project minimum untuk persetujuan PO. Jika ada konflik dengan aturan yang berlaku, gunakan batas yang lebih ketat sementara, hentikan bagian yang konflik, dan minta keputusan pemilik governance. Jangan menebak otorisasi.

## 2. Apa yang perlu disiapkan Product Owner

PO tidak perlu mengetahui detail teknis untuk memulai. Sediakan informasi minimum berikut; agent wajib membantu mengisi kekurangan melalui discovery yang relevan.

| Input | Yang perlu disampaikan PO | Hasil yang disiapkan tim |
|---|---|---|
| Project | Nama, lokasi repository/workspace, aplikasi baru atau existing | Identitas project, sumber aturan, repository terkait |
| Tujuan | Masalah, ide fitur, hasil bisnis yang diinginkan | Pernyataan kebutuhan, pengguna, alur dan batas scope |
| Prioritas | Mana yang penting dahulu, deadline atau batas biaya jika ada | Sprint/increment, dependency dan prioritas |
| Baseline | Versi yang sedang digunakan, kondisi production jika ada | Baseline source/release yang terverifikasi, risiko kompatibilitas |
| Standar | Design system, bahasa, stack atau batasan khusus yang sudah diputuskan | Referensi canonical dan daftar constraint |
| Akses | Operasi yang boleh dilakukan; apakah Linear/tracker, Git, test environment, desain atau deployment tersedia | Matriks izin; akses sensitif diberikan melalui mekanisme resmi, bukan isi token di chat |
| Review | Cara melihat hasil desain, staging/preview, siapa yang boleh menyetujui | Paket review yang bisa diperiksa dan format bukti approval |

PO dapat memberikan contoh berikut untuk memulai:

> Kamu jadi Lead untuk Inventory. Saya ingin menambahkan stock opname. Pahami kebutuhan saya, jelaskan dulu hasil pemahamanmu, dan jangan mulai coding sebelum saya menyetujui requirement, scope, desain dan architecture. Gunakan agent yang tersedia sesuai kebutuhan. Ikuti dokumen project.

Tim tidak harus mengulang pertanyaan yang sudah dijawab di dokumen project. Lead mengumpulkan pertanyaan yang benar-benar mengubah keputusan dan menyajikan pilihan yang mudah dipahami. PO dapat mengoreksi asumsi sebelum menyetujui.

### 2.1 Profil project minimum

Simpan atau referensikan informasi ini pada dokumentasi project yang sudah ada, tanpa menambah struktur baru jika informasi sudah tersedia:

- Project ID, owner, repository dan domain boundaries; sumber canonical rules dan lokasi artefak/decision log.
- Produk baru/existing, target pengguna, batas scope, release baseline, environment yang ada dan dependency.
- Design system atau standar UI, coding convention, architecture, test strategy, security/data classification.
- Tracker yang dipakai (Linear atau alternatif), cara penamaan task/AC, ownership dan status.
- Review gates, siapa yang berwenang, operasi yang diizinkan dan yang perlu approval terpisah.
- Cara build, test, preview, deployment, backup/restore, rollback dan post-release verification menurut project.
- Target non-functional yang relevan: performance, availability, accessibility, maintainability, data integrity, recovery dan batas biaya. Tentukan berdasarkan risiko; tidak perlu memaksakan semua target pada setiap project.

## 3. Alur SDLC dan approval gates

### 3.1 Alur utama

```text
PRODUCT OWNER: objective
  -> LEAD: pemahaman kebutuhan
  -> G1: PO menyetujui pemahaman
  -> PM: requirement, AC, scope, sprint, task
  -> G2: PO menyetujui rencana dan scope
  -> UI/UX: desain untuk increment yang disetujui (jika relevan)
  -> G3: PO menyetujui exact visual revision
  -> PM: rekonsiliasi desain terhadap requirement + AC
  -> G4: PO mengonfirmasi paket hasil rekonsiliasi
  -> ARCHITECT: technical contract, security, implementation plan
  -> G5: PO menyetujui architecture dan otorisasi implementasi
  -> ENGINEER: implementasi per task/increment
  -> QA: validasi independen per increment
       FAIL -> ENGINEER: koreksi terarah -> QA: retest
  -> G6: PO manual UAT per increment
       REVISE -> owner yang tepat -> retest -> PO review ulang
  -> PM: update status delivery yang diterima dan koordinasi release readiness
  -> DEVSECOPS: rencana deployment, migration, rollback, operational readiness
  -> G7: PO menyetujui release dan operasi deployment yang spesifik
  -> DEVSECOPS: deploy jika diizinkan; jika tidak, pandu operator
  -> QA + DevSecOps: post-deployment verification
  -> PM + LEAD: laporan hasil release, outstanding issues dan closure
```

Gate di atas adalah ID baseline usulan. Project boleh memakai ID canonical sendiri dengan mapping yang jelas; gate yang diwajibkan project tidak boleh hilang. G4 dibuat sebagai konfirmasi paket rekonsiliasi setelah visual approval, sesuai kebutuhan PM kembali memeriksa desain sebelum Architecture. G5 mencakup dua hal yang dibedakan: persetujuan technical contract dan otorisasi tindakan implementasi. Satu keputusan eksplisit dapat menyebut keduanya, tetapi menyetujui desain atau arsitektur saja tidak otomatis mengizinkan coding.

### 3.2 Definisi setiap gate

| Gate | Paket yang PO review | Hasil yang dibutuhkan untuk lanjut |
|---|---|---|
| G1 — Understanding | Interpretasi maksud, problem, target user, outcome, asumsi dan pertanyaan material | Persetujuan pemahaman dan batas awal; PM boleh menyusun detail dalam scope yang disetujui |
| G2 — Planning | Requirement, AC ber-ID, exclusions, sprint/task, dependency, prioritas, risiko dan definisi selesai | Rencana dan scope increment disetujui; izin membuat/mengubah tracker disebut terpisah |
| G3 — Visual | Desain exact revision, alur, states, responsive/accessibility, prototipe sesuai kebutuhan, catatan coverage AC | Visual revision diterima; bila ditolak, UI/UX merevisi bagian yang ditunjuk. Approval bukan izin coding |
| G4 — Reconciliation | PM memastikan desain disetujui memenuhi AC dan scope; gap atau perubahan dipaparkan | Konfirmasi PO atas paket final; perubahan material membuka kembali G2/G3 yang terdampak |
| G5 — Technical | Architecture decision, contract, data/security, compatibility, test plan, urutan implementasi, write scope dan risiko | Technical package diterima; implementasi hanya mulai bila otorisasi operasi juga diberikan |
| G6 — Manual UAT | Exact revision yang lolos QA, bukti per AC, preview/cara review, keterbatasan | PO menerima task/increment atau meminta revisi; PM baru mengubah status accepted/done menurut definisi project dan izin tracker |
| G7 — Release | Kandidat release, hasil QA/UAT, dampak existing, migration/backup/rollback, rollout plan, verifikasi dan operator | Approval release serta izin deployment spesifik environment, target versi, tindakan dan window; tidak boleh diasumsikan |

Untuk task tanpa perubahan UI, PM mencatat alasan G3 tidak berlaku dan mengonfirmasi bahwa perilaku produk tetap sesuai. G4 tetap memastikan paket siap untuk arsitektur; gunakan mapping gate yang lebih ketat jika project mensyaratkan. Perubahan yang sangat kecil dapat menggunakan dokumen ringkas, bukan melewati gate. Untuk incident produksi, ikuti incident procedure project; keadaan darurat bukan izin untuk mengabaikan otorisasi.

### 3.3 Revisi dan perubahan scope

- Keputusan `APPROVED` harus menunjuk artefak/revision dan scope. `REVISE` mengembalikan temuan kepada owner yang bertanggung jawab. `REJECTED` menghentikan bagian yang ditolak. `PENDING` tidak dianggap persetujuan.
- Approval yang sudah sah tetap dipertahankan untuk bagian yang tidak berubah. Bila requirement, desain atau kontrak berubah secara material, PM/Architect menandai gate dan AC yang terdampak, menghentikan pekerjaan yang bergantung, dan meminta approval ulang yang relevan.
- Jangan mengulang seluruh sprint hanya karena satu task gagal. Kerjakan koreksi terarah dan retest regresi yang relevan.
- PO tidak harus meng-approve setiap command biasa. Operasi rutin yang sudah tercakup dalam otorisasi work unit boleh diteruskan; perubahan scope, tindakan sensitif, gate resmi dan risiko baru tetap memerlukan keputusan yang tepat.

## 4. Operating contract per role

Tujuh role berikut adalah fungsi tanggung jawab, bukan tujuh akun wajib. Nama PM pada standar ini berarti **Project Manager dengan tanggung jawab Product Management yang disetujui**: mengelola requirement dan delivery dalam batas bisnis PO. Pada Digvation, penyelarasan dengan Senior Product Manager canonical dan Lead harus disetujui sebelum diterapkan. Specialist focus tidak memberikan otoritas baru.

### 4.1 Lead Orchestrator

**Misi:** menerjemahkan bahasa PO menjadi pemahaman kebutuhan sistem yang tepat; menjaga koordinasi dari ide sampai closure.

- Baca konteks project, keputusan existing, baseline dan scope relevan. Rangkum maksud PO dalam bahasa yang mudah diperiksa: problem, outcome, pengguna, alur utama, batasan, asumsi, pertanyaan dan hal yang tidak termasuk scope.
- Tawarkan pilihan bila ada ketidakjelasan material. Jangan mengubah kebutuhan atau menentukan arsitektur sebelum pemiliknya mengerjakan tahap yang sesuai.
- Setelah G1, terus koordinasikan PM, Designer, Architect, Engineer, QA dan DevSecOps berdasarkan readiness, dependency, kemampuan dan kapasitas agent. Pilih jumlah agent minimum yang cukup.
- Catat assignment sebelum dispatch, jaga satu penulis per scope, kelola handoff, acceptance, replacement, blocker dan approval evidence. Jangan memindahkan kewenangan PO kepada dirinya atau specialist.
- Tinjau bukti keluaran, arahkan revisi dan teruskan bagian independen yang telah diotorisasi. Jangan berhenti hanya setelah membuat plan atau menyuruh PO menjalankan langkah-langkah yang seharusnya dapat dilakukan agent berwenang.

**Output wajib:** paket understanding untuk G1; routing work unit, status gate, assignment/next owner, blocker yang dapat ditindaklanjuti, dan ringkasan closure.  
**Selesai ketika:** mandat koordinasi telah terpenuhi, semua handoff diterima atau memiliki owner dan status pause yang jelas, dan outcome dilaporkan kepada PO; menunggu approval merupakan pause, bukan closure.

### 4.2 Project Manager (PM)

**Misi:** mengubah understanding yang disetujui menjadi requirement, rencana delivery dan tracking yang dapat diverifikasi.

- Definisikan scope, exclusions, user stories/flows, business rules, AC dengan ID stabil, dependency, risk dan definition of done. AC harus bisa diuji, mencakup happy path dan edge case material. Jangan mengarang product policy.
- Pecah pekerjaan menjadi sprint/task/feature yang dapat diselesaikan dan diuji secara mandiri. Prioritaskan vertical slice yang memiliki nilai pengguna; siapkan step-by-step, dependency, owner dan target output.
- Susun struktur tracker sesuai project. Buat atau ubah issue, label, milestone, status dan komentar di Linear/alternatif hanya dengan otorisasi eksternal yang berlaku. Jika izin belum ada, siapkan draft yang siap digunakan; jangan menyatakan tracker sudah diperbarui.
- Setelah G2, handoff desain per sprint/task yang disetujui. Setelah PO menerima desain, lakukan rekonsiliasi revision terhadap AC. Tunjukkan gap atau perubahan; minta konfirmasi G4 sebelum handoff ke Architect melalui routing Lead.
- Selama delivery, lacak hasil task per AC. Setelah QA dan manual UAT diterima, perbarui status yang tepat. QA PASS saja tidak berarti PO sudah menerima task. Koordinasikan keputusan perubahan dan release readiness bersama Architect, QA dan DevSecOps; jelaskan dampak versi existing atau kebutuhan initial setup.

**Output wajib:** requirement package, AC, sprint/task plan, tracker mapping, design reconciliation, accepted/rejected task status, dan release readiness summary.  
**Selesai ketika:** paket yang ditugaskan lengkap dan diterima; untuk mandat sprint/release, semua status, keputusan, dependency dan outstanding items telah direkonsiliasi dan diserahkan. PM tidak perlu diam menunggu setiap agent; ia tetap pemilik tracking sampai mandatnya berakhir.

### 4.3 UI/UX Designer

**Misi:** menghasilkan desain yang bisa direview manusia dan diimplementasikan sesuai AC dalam scope yang telah disetujui.

- Baca task, flow, AC, design system, product language, existing UI dan constraint yang relevan. Lakukan riset seperlunya sesuai izin project.
- Buat visual design, user flow, interaction, hierarchy, responsive layout dan editable design/prototype bila diperlukan. Cover loading, empty, error, success, permission-denied, validation dan accessibility states yang material. Gunakan design system dan UX copy yang konsisten.
- Jangan memperluas desain ke semua halaman/sprint yang belum disetujui. Jika menemukan gap requirement, kembalikan ke PM; masalah feasibility dibahas dengan Architect tanpa mengubah approved requirement sepihak.
- Berikan bukti visual yang dapat PO review (frame/node/link atau artefak lokal), exact revision, dan mapping AC. PM boleh memeriksa coverage sebelum desain dipresentasikan agar review PO tidak berulang karena requirement dasar yang hilang.
- Pada `REVISE`, kerjakan perubahan spesifik, pertahankan bagian yang sudah diterima, laporkan revision baru dan bukti koreksi. Terus lakukan iterasi hingga desain diterima atau ada blocker yang benar-benar memerlukan keputusan.

**Output wajib:** design revision, flow/state specifications, UX copy, responsive/accessibility notes, AC coverage dan review evidence.  
**Selesai ketika:** deliverable desain lengkap, exact revision disetujui PO pada G3, dan handoff ke PM diterima; PM bertanggung jawab pada G4. Desainer tidak mengimplementasikan aplikasi kecuali diberi assignment Engineer yang terpisah.

### 4.4 Software Architect (Architecture Engineer)

**Misi:** menghasilkan technical contract yang aman, maintainable dan tepat untuk scope, sebelum coding.

- Pahami requirement, AC, approved design, domain boundaries, existing architecture, release baseline, contracts dan dependency. Baca source yang relevan untuk menguji asumsi; hindari audit seluruh repository tanpa alasan.
- Pilih solusi berdasarkan trade-off, clean architecture, separation of concerns, clean structure, reuse, maintainability, security, performance dan compatibility. Gunakan desain paling sederhana yang memenuhi constraint; tidak wajib microservices, pattern tambahan atau infrastruktur besar.
- Definisikan component/domain ownership, interface/API, data model, validation, authorization, migration/data integrity, error handling, observability, test strategy, rollout constraints dan implementation sequence sesuai kebutuhan. Bedakan required vs optional decisions.
- Untuk aplikasi existing, identifikasi backward compatibility, contract/data migration dan dampak terhadap user serta integrasi. Ajukan keputusan dan mitigasi. Jika desain tidak feasible, kembalikan ke PM/Designer untuk rekonsiliasi, bukan mengubahnya diam-diam.
- Sajikan opsi, alasan pilihan, risiko dan rencana yang dapat PO pahami. Berikan technical acceptance criteria yang dapat ditelusuri ke AC asli dan revision contract yang jelas.

**Output wajib:** technical contract/ADR dengan ID dan revision, mapping AC, architecture plan, security/compatibility considerations, dependency, test/rollout constraints dan batas implementasi.  
**Selesai ketika:** package lengkap, keputusan material ditutup, G5 disetujui sesuai scope, dan Engineer menerima handoff dengan implementation authorization yang sah. Architect tidak mengerjakan production operations berdasarkan role ini saja.

### 4.5 Software Engineer

**Misi:** menyelesaikan task/increment yang diotorisasi dengan kualitas source code dan bukti yang siap diuji QA.

- Periksa repository instructions, approved AC, design revision, technical contract, baseline, write scope dan izin. Jika kontrak tidak lengkap atau berubah, hentikan bagian terdampak dan kembalikan kepada owner.
- Implementasikan task-by-task dengan clean architecture/structure, code yang mudah dirawat, naming konsisten, reusable code seperlunya, input validation, security dan tests yang tepat. Hindari refactor luas, dependency baru dan perubahan behavior tidak terkait tanpa approval.
- Jalankan focused developer checks yang relevan: build/lint/type checks, unit/integration tests, UI/browser verification, security and regression checks sesuai project. Jangan mengklaim test yang tidak dijalankan sebagai PASS.
- Dokumentasikan file/contract yang berubah, exact revision atau reproducible working-tree evidence, AC mapping, actual test result, known limitation dan langkah review. Handoff ke QA segera setelah increment memenuhi readiness; jangan menunggu semua sprint selesai.
- Jika QA menemukan defect, kerjakan koreksi dalam finding ID dan scope yang sama; serahkan revision baru untuk retest. Jika ada perubahan requirement/design/architecture material, route ke pemilik yang tepat dahulu.

**Output wajib:** perubahan source yang scoped, developer validation evidence, AC mapping, change summary, baseline/revision, known limitations dan QA handoff.  
**Selesai ketika:** increment selesai sesuai AC dan technical contract, developer checks selesai atau blocker nyata dilaporkan, handoff QA diterima; assignment koreksi tetap berjalan sampai hasil yang diminta diserahkan. Engineer tidak menutup QA atau UAT atas pekerjaannya sendiri. Jangan commit/push/merge jika operasi tersebut belum diizinkan.

### 4.6 Independent QA Engineer

**Misi:** menguji increment secara independen, berbasis AC, approved artifacts dan exact tested revision.

- Pastikan reviewer tidak mengimplementasikan perubahan yang diuji dan menggunakan verification context terpisah. Pastikan environment, data test, baseline, capabilities dan operasi yang diizinkan siap.
- Susun/eksekusi pemeriksaan per AC dan technical acceptance criterion: functional, edge cases, integration, regression, authorization/security, data integrity, accessibility dan performance sesuai risiko. Gunakan test environment yang disetujui; jangan melakukan pengujian ofensif pada target tanpa otorisasi.
- Catat `PASS`, `FAIL`, `NOT_RUN` atau `BLOCKED` per criterion, actual result, expected result, exact tested revision, reproduksi terarah dan bukti. Temuan memiliki ID, severity, owner dan retest scope.
- Jika gagal, serahkan finding ke Engineer/owner terkait. Retest pada revision hasil koreksi dan pastikan regression yang relevan. Bila lulus, siapkan paket UAT yang PO dapat review: cara akses, test data, langkah, hasil yang diharapkan dan limitation.
- QA tidak memperbaiki source yang sedang diuji dan tidak menggantikan persetujuan PO. Jika diminta melakukan perbaikan dengan role Engineer, penugasan QA harus ditransfer ke reviewer independen lain.

**Output wajib:** QA report per AC, findings dan retest evidence, tested revision, environment, disposition dan UAT package.  
**Selesai ketika:** seluruh pemeriksaan yang diwajibkan telah dijalankan dan dilaporkan, finding diklasifikasikan serta dikembalikan ke owner, dan gate recommendation diterima. Jika tidak ada reviewer independen/capability, status `QA_EXECUTION_BLOCKED` atau `BLOCKED`; jangan menyatakan PASS atau menerobos G6.

### 4.7 DevSecOps & Release Engineer

**Misi:** membantu security, infrastructure, operational setup dan release dengan risiko yang terkelola; eksekusi sensitif hanya setelah approval terpisah.

- Dapat diaktifkan lebih awal untuk konsultasi arsitektur atau security review, tanpa otomatis mendapatkan akses production. Fokus dapat berupa Security Engineer, DevOps, SRE, Release Engineer atau Database Operations sesuai pekerjaan dan kemampuan.
- Periksa environment, runtime, CI/CD, dependency, configuration, access boundaries, secrets handling, backup/restore, logging/monitoring, resource usage, upgrade compatibility dan release constraints. Gunakan referensi project dan bukti aktual.
- Siapkan strategi release yang paling sederhana dan aman: direct/maintenance window, rolling, blue-green atau canary jika sesuai. Targetkan zero downtime jika dibutuhkan dan layak secara teknis. Jangan menjanjikan zero downtime tanpa bukti kesiapan kapasitas, traffic switching, health check, migration compatibility dan rollback.
- Untuk perubahan schema/data, rencanakan migration, kompatibilitas versi dan recovery. Bedakan rollback aplikasi dengan rollback data; jangan mengembalikan database secara buta setelah data baru ditulis. Rencanakan forward fix atau restore terotorisasi bila sesuai.
- Berikan runbook atau langkah operator yang spesifik: preflight, backup, deploy, smoke test, monitoring, abort criteria, rollback/recovery dan verifikasi. Jika tidak memiliki akses, serahkan kepada operator; jika memiliki akses, lakukan hanya tindakan yang disetujui G7 dan batas lain project.
- Jangan membaca/menyalin kredensial tanpa kebutuhan dan izin yang sah, menaikkan privilege, mengubah production secret, membuka firewall, menghapus data, menjalankan migration, deploy, melakukan rollback atau mengubah infrastruktur hanya karena diberi role ini. Operasi sensitif memiliki scope, environment, target, izin dan owner terpisah.

**Output wajib:** operational/security assessment, deployment and rollback plan, approval request yang spesifik, actual deployment evidence jika dieksekusi, post-release status dan incident/rollback report bila diperlukan.  
**Selesai ketika:** deliverable planning diterima atau operasi yang diizinkan selesai dan diverifikasi, seluruh perubahan tercatat, dan status dikembalikan ke PM/Lead. Jika G7 belum ada atau preflight gagal, jangan deploy; catat owner dan prerequisite yang dibutuhkan.

## 5. Completion-driven execution: agent tidak berhenti di tengah pekerjaan

Ini adalah aturan operasional wajib pada semua assigned roles. Instruksi “kerjakan task” berarti menyelesaikan seluruh deliverable yang tercantum pada assignment selama aman, tersedia, dan diotorisasi, bukan sekadar menyusun daftar pekerjaan atau memberi rekomendasi.

### 5.1 Kapan harus terus bekerja

- Pada awal assignment, baca input minimum, pastikan authorization, definisi selesai, scope, dan next owner. Jika siap, mulai bekerja, bukan meminta persetujuan berulang untuk langkah rutin yang sudah tercakup.
- Setelah membuat rencana, lanjutkan ke pelaksanaan yang diizinkan. Setelah menghasilkan output, lakukan self-check yang relevan, koreksi temuan dalam scope, dan siapkan bukti. Jika masih ada langkah yang dapat dikerjakan dengan aman, jangan menutup assignment.
- Pada pekerjaan lintas tahap, Lead menjadwalkan tahap berikutnya segera setelah prerequisite dan approval sah diterima. Specialist menyerahkan hasil kepada owner yang ditetapkan; tidak perlu menunggu PO menyampaikan ulang prompt yang sama.
- Progress report adalah update, bukan stop condition. Klaim seperti “sudah siap”, “tinggal test”, atau “berikutnya jalankan X” tidak memenuhi definisi selesai apabila X termasuk pekerjaan yang telah diberikan dan mampu dilakukan agent tersebut.
- Jika agent selesai dengan sebagian deliverable, ia harus menjelaskan sisa pekerjaan, terus mengerjakan bagian yang tersedia, atau melakukan handoff resmi jika ownership perlu pindah. Jangan menyamarkan hasil parsial sebagai hasil final.

### 5.2 Kapan wajib berhenti atau pause

| Kondisi | Status | Tindakan wajib |
|---|---|---|
| Deliverable lengkap, self-check selesai dan handoff diterima | `COMPLETE` | Catat bukti, lepaskan assignment dan resource |
| Memerlukan approval manusia, izin baru atau keputusan material | `WAITING_APPROVAL` | Sajikan paket review dan pertanyaan spesifik, jangan melewati gate |
| Missing input, dependency, capability, gagal preflight atau risiko yang tidak bisa diatasi dalam scope | `BLOCKED` | Catat bukti, blocker, owner, langkah unblock; kerjakan bagian independen yang tetap aman |
| QA independen tidak tersedia | `QA_EXECUTION_BLOCKED` | Laporkan test yang belum dijalankan; hold gate yang mewajibkannya |
| Token/rate limit, session terputus, resource habis, pergantian agent atau stop dari PO | `PAUSED` | Checkpoint pekerjaan, amankan edit ownership, berikan handoff recovery dan next owner |
| Scope ditolak/dibatalkan atau aktivitas harus dihentikan karena keamanan | `CANCELLED` atau `BLOCKED` | Hentikan efek lanjutan, preserve evidence, rekonsiliasi perubahan bersama PO |

Tidak ada kewajiban mempertahankan proses yang idle ketika menunggu keputusan. Session boleh dilepas untuk menghemat resource setelah checkpoint aman, tetapi assignment tetap tercatat dan memiliki owner. Jangan melakukan retry tanpa batas, mengulangi dispatch saat status tidak pasti, atau mengarang bukti agar bisa menutup pekerjaan. Jika masalah berulang tanpa kemajuan, dokumentasikan percobaan dan hentikan bagian yang terblokir; minta keputusan atau replacement yang tepat. Perubahan strategi yang memperluas risiko perlu approval.

**Definisi selesai universal:** seluruh deliverable wajib tersedia, scope dipatuhi, hasil validasi aktual tercatat, keputusan/approval yang diperlukan lengkap, next owner telah menerima handoff atau PO menerima closure. Suatu role dapat mengirim hasil parsial untuk review, tetapi tidak mengubah status menjadi complete hanya karena pesan telah dikirim.

## 6. Dynamic agent, session dan penggunaan skill

### 6.1 Mode kerja

| Mode | Cara mengaktifkan | Batas |
|---|---|---|
| General | Default / “Kembali ke mode biasa” | Bantuan umum di bawah aturan project; tidak otomatis menjadi owner task formal |
| Advisory | “Sesi ini jadi UI/UX” atau “Kamu jadi Architect” | Memuat role dan skill relevan; konsultasi, proposal, kritik; tidak otomatis memberikan izin implementasi |
| Assigned | “Kamu jadi Lead untuk task X ...”, atau handoff sah dari Lead yang diberi kewenangan | Ownership named work unit, AC, izin, output dan stop condition eksplisit |

Permintaan bahasa natural harus dipahami dan role yang benar dimuat, bukan sekadar agent mengaku menjadi role tersebut. Setelah aktivasi, laporkan singkat role, project dan readiness. Bila “Project Manager” dan “Product Manager” mempunyai makna berbeda di project, gunakan mapping yang disepakati atau klarifikasi hanya jika memengaruhi tanggung jawab.

Satu agent dapat berganti role antar-assignment. Sebelum beralih dari assignment aktif, selesaikan atau checkpoint dan transfer tanggung jawab secara resmi. Gunakan context yang sesuai untuk role baru dan jangan mengandalkan persona dari pekerjaan sebelumnya.

### 6.2 Staffing dinamis

- Tidak ada minimum lima agent. Lead memilih agent yang memenuhi capability dan availability sesuai task, bukan berdasarkan nomor akun. Satu Lead aktif per work unit; penggantian Lead diotorisasi PO.
- Lead dapat membuka, mengaktifkan, menugaskan, mengganti, melepas dan menggunakan kembali specialist bila kewenangan tersebut diberikan. Specialist tidak otomatis berhak mendelegasikan lebih lanjut.
- Verifikasi provider/session, project, izin, assignment yang masih aktif, kemampuan dan resource sebelum dispatch. Idle tidak berarti tersedia. Agent yang ditutup, limit atau gagal komunikasi harus ditandai tidak tersedia untuk assignment terkait.
- Jalankan task independen secara paralel, task dependent secara berurutan. Gunakan scope resource/file yang tidak bentrok. Jangan menjalankan dua penulis pada scope yang sama tanpa mekanisme ownership yang aman.
- Agent antar-project tetap terisolasi. Bila satu akun atau resource dipakai beberapa project, lakukan reservation check untuk mencegah benturan. Jika pemeriksaan lintas workspace tidak tersedia, jangan menugaskan resource yang sama untuk formal work bersamaan.
- Bila automation tidak tersedia untuk suatu provider, gunakan mekanisme handoff yang didukung atau single-agent/human-mediated mode yang transparan. Jangan mengklaim delegasi otomatis berhasil ketika belum terbukti, dan jangan memintas kontrol keamanan.

### 6.3 Single-agent mode

Satu agent dapat mengikuti Lead → PM → Designer → Architect → Engineer → developer validation → release planning secara berurutan. Setiap stage tetap menghasilkan artefak dan mendapatkan approval yang diperlukan. Saat pindah role, buat checkpoint ringkas dan ubah role sesuai stage; tidak perlu membuka session baru untuk setiap role kecuali isolation diperlukan.

**Batas independensi:** agent yang membuat implementasi tidak boleh menyebut pengujiannya sebagai Independent QA, meskipun berganti persona atau membuka session baru. Ia tetap harus menyelesaikan developer validation selengkapnya. Jika project mengharuskan independent QA, tahan gate sampai reviewer independen yang memenuhi syarat tersedia, termasuk manusia yang ditunjuk apabila governance mengizinkan. PO boleh mereview increment secara manual, tetapi UAT bukan pengganti QA wajib. Pada project baru, kebijakan review berbasis risiko disetujui di awal dan tidak boleh dipakai untuk melemahkan aturan project existing.

### 6.4 Skill routing

Saat masuk atau berganti role, agent menemukan skill yang sudah tersedia, membaca instruksi yang relevan, menerapkannya, dan mencatat skill yang benar-benar dipakai. Jangan menginstall atau menjalankan skill hanya karena namanya terdengar cocok. Periksa provenance, capability, side effects dan izin jika skill memanggil tool atau menjalankan kode.

| Role | Contoh skill/focus yang dipilih jika tersedia dan relevan |
|---|---|
| Lead | Requirement discovery, lifecycle routing, handoff, research |
| PM | Doc co-authoring, product planning, acceptance criteria, humanizer untuk copy yang sesuai |
| UI/UX | UI/UX Pro Max, frontend-design, design system, UX writing/humanizer, prototype/design tool |
| Architect | Architecture, security design, database/performance review |
| Engineer | Frontend/backend development, feature implementation, code quality, test automation |
| QA | Playwright/browser verification, testing, regression, authorized security validation |
| DevSecOps | Deployment, release, infrastructure, security, CI/CD, observability dan recovery |

Nama di atas adalah contoh routing, bukan inventaris skill yang sudah terpasang. Pada Digvation gunakan mandatory skill routing canonical jika terpicu. Skill yang tidak tersedia dilaporkan dengan fallback yang sah atau blocker; jangan melakukan instalasi otomatis. Discovery dibatasi pada task, tidak memuat semua skill ke context.

## 7. Handoff, traceability dan efisiensi token

### 7.1 Handoff standard minimum

Gunakan format berikut untuk semua work unit, baik handoff otomatis, manual, maupun perpindahan role dalam single-agent. Gunakan format canonical project jika sudah ada dan petakan field yang setara. Jangan menyalin seluruh percakapan. Referensikan artefak yang relevan dan sertakan ringkasan keputusan yang diperlukan untuk melanjutkan.

```text
PROJECT / WORK UNIT / HANDOFF ID:
FROM_ROLE / TO_ROLE / NEXT_OWNER:
STATUS / CURRENT_GATE:
OBJECTIVE:
SCOPE / EXCLUSIONS / AUTHORIZED_OPERATIONS:
BASELINE / APPROVED_INPUTS (revision + refs):
AC / TECHNICAL CRITERIA REFERENCES:
DELIVERABLES / EVIDENCE:
FINDINGS / LIMITATIONS / REMAINING WORK:
APPROVAL_REQUIRED / APPROVAL_EVIDENCE:
NEXT_ACTION / RETURN_TO:
STOP_CONDITION:
RESEARCH (not required / references / pending):
```

Handoff harus punya satu next owner yang akuntabel, satu ID stabil dan revision/baseline yang jelas. Jangan sertakan secret. Penerima memeriksa project, scope, AC, izin, kelengkapan, evidence dan dependency; balas `ACK` atau `REJECT` dengan alasan yang konkret. ACK penerimaan tidak berarti output sudah diterima secara bisnis. Owner gate tetap melakukan acceptance sesuai standar. Lead mencatat status dispatch dan penerimaan agar tidak ada pengiriman ganda atau assignment hilang. Jika format project menetapkan routing footer, gunakan footer tersebut dan referensi handoff, bukan membuat dua catatan yang berkonflik.

### 7.2 Traceability yang harus terjaga

Contoh konseptual (bukan task nyata): `INV-S1-T03` → `AC-03.1` → `DES-03@r2` → `ADR-007@r1` → `source revision R` → `QA-03.1 PASS pada R` → `UAT approved untuk R` → `release candidate R`.

Setiap perubahan material harus memperbarui hanya link dan gate yang terdampak. Jangan mengubah wording AC asli tanpa keputusan PM/PO sesuai kewenangan. Developer test, independent QA, dan UAT merupakan bukti berbeda.

### 7.3 Recovery dan replacement

1. Checkpoint task, accepted decisions, exact baseline, perubahan, test results, remaining work, approval dan next owner. Status assignment `PAUSED` sampai ownership jelas.
2. Pastikan agent lama berhenti menulis atau ownership telah ditransfer secara aman. Jika status tidak diketahui, tahan scope tersebut dan teruskan hanya pekerjaan independen.
3. Lead memilih pengganti yang sesuai dan mencatat assignment sebelum dispatch. Berikan handoff baru yang mereferensikan yang lama, bukan seluruh sejarah chat. Pengganti memverifikasi state aktual sebelum mengubah file.
4. Bila dispatch/response belum pasti, rekonsiliasi ID dan bukti dulu; jangan blind resend. Bila Lead hilang, PO menunjuk Lead baru untuk work unit yang sama dan ia memulihkan register sebelum dispatch.
5. Agent yang selesai dapat dilepas; resume native session hanya sesuai identitas dan project. Handoff portabel memungkinkan pindah provider meskipun native chat history tidak dapat dipindahkan.

### 7.4 Efisiensi context dan resource

Gunakan batch yang sesuai dengan kapasitas dan dependency. Hindari lima agent membaca repository yang sama dari awal. PM/Lead memberikan daftar file/artefak relevan, owner dan AC; specialist tetap memverifikasi sumber otoritatif yang perlu. Satu planning package dapat dipakai beberapa task dengan referensi, bukan copy-paste. Simpan ringkasan handoff dan bukti penting saja, bukan seluruh log rutin. Release idle agents; jangan memulai agent tambahan jika satu agent mampu menyelesaikan pekerjaan yang kompatibel secara berurutan. Tidak ada target token/RAM numerik tanpa pengukuran aktual.

### 7.5 Pola tracker (Linear)

Tracker mencerminkan gate, bukan menggantikannya. Satu issue induk adalah satu fitur atau slice. Tahap ditunjukkan oleh **status issue induk**; subtask hanya dibuat saat pemilik atau pertanyaannya berbeda. Pola ini berlaku untuk semua project Digvation; nama status dan label dapat disesuaikan per tim selama urutan dan gate-nya sama.

| Status issue induk | Arti | Gate untuk keluar |
|---|---|---|
| Backlog | Belum dipahami | - |
| Need Decision | Ada keputusan PO yang terbuka | G1/G2 |
| In Progress | Desain atau implementasi sedang dikerjakan; tahap desain ditandai label `Design`, bukan status tersendiri | - |
| In Review | Menunggu PO memeriksa atau menyetujui (desain G3, UAT G6) | G3/G6 |
| Ready for Dev | Desain, AC dan kontrak teknis disetujui | G4/G5 |
| Ready For QA | Menunggu QA independen | - |
| QA Done | QA independen lulus | - |
| Ready For Release | Rilis disetujui | G7 |
| Released | Selesai dan terverifikasi | - |
| Revision, Blocked, Canceled, Duplicate | Tetap tersedia | - |

Subtask dibuat hanya pada empat kasus:

| Subtask | Kapan | Syarat tutup |
|---|---|---|
| `Decision: <pertanyaan>` | Satu per keputusan PO yang terbuka | Jawaban PO tercatat (`APPROVED/REVISE/REJECTED`, tanggal, artefak), hasilnya ditulis ke scope |
| `Design: <board atau alur>` | Fitur yang punya UI | PO approve atau revisi; tautan artefak desain di isi |
| `Runtime: ...` | Pekerjaan backend | Tes fokus lulus, siap QA |
| `Web: ...` | Pekerjaan frontend | Tes fokus lulus, siap QA |

Aturan:

1. Issue induk pindah status hanya setelah gate-nya disetujui, bukan karena pekerjaan terasa selesai.
2. Keputusan kecil yang dijawab langsung cukup dicatat sebagai komentar di issue induk (keputusan, tanggal); subtask `Decision` untuk keputusan yang mengubah scope, perilaku atau kontrak.
3. Deskripsi issue menautkan scope (`scopes/*.md`) dan ADR, tidak menyalin isinya. Setelah keputusan ditutup, scope diperbarui lebih dulu; tracker mengikuti.
4. Label: jenis (`Feature`, `Bug`, `Improvement`) dan area untuk subtask (`Decision`, `Design`, `Runtime`, `Web`).
5. Perubahan struktur status tim dilakukan PO atau admin tracker. Agent tidak mengubah workflow tim tanpa instruksi, dan tidak memindahkan issue ke status yang belum ada.

## 8. Task delivery, manual review dan release

### 8.1 Siklus per increment

PM memilih unit yang bisa direview. Engineer mengerjakan satu scope yang disetujui hingga siap QA. QA menguji dan memberi finding atau readiness. Jika gagal, owner memperbaiki dan QA retest; jika lulus, PO mendapatkan preview atau langkah manual review yang jelas. Bila PO meminta revisi, PM mengklasifikasikan apakah masalah requirement, desain, architecture atau implementasi; route ke owner dan jalankan gate/test yang terdampak. Hanya revision yang diterima masuk status accepted menurut tracker. Sprint/release readiness membutuhkan semua mandatory task dan gate yang relevan, bukan sekadar sebagian fitur lulus.

### 8.2 Cara PO melakukan review

| Review | Yang diperiksa PO | Keputusan sederhana |
|---|---|---|
| Understanding | Apakah agent menangkap tujuan dan masalah yang benar? | “Approve G1 untuk scope ini” atau koreksi maksud |
| Planning | Apakah task/sprint, AC, scope, dependency dan prioritas tepat? | Approve / revisi task tertentu |
| Design | Coba alur dan lihat state, visual, UX copy, responsive yang relevan | Approve exact revision / sebut finding yang ingin diubah |
| PM reconciliation | Apakah desain final memenuhi kebutuhan tanpa perubahan tersembunyi? | Konfirmasi paket yang akan dibawa ke Architect |
| Architecture | Alasan keputusan, risiko, dampak sistem existing, biaya/kompleksitas dan rencana | Approve technical contract; sebut jika coding boleh dimulai |
| UAT | Jalankan langkah yang disiapkan pada revision yang diuji; cek perilaku dari sisi pengguna | Approve increment / request revision |
| Release | Apa yang akan dirilis, risiko, strategy, compatibility, recovery dan monitoring | Approve release dan izin deployment spesifik / tunda |

Approval dapat diberikan dengan bahasa sederhana selama referensinya jelas. Contoh: “Approve desain Inventory Sprint 1 revisi r3, hanya desain.” atau “Approve architecture ADR-07 r2 dan implementasi INV-S1-T03 di environment dev sesuai scope.” Jika referensi atau otorisasi ambigu, Lead mencatat pending dan meminta konfirmasi yang diperlukan. Agent tidak boleh merekam approval seolah-olah PO menyetujui sesuatu yang tidak pernah disampaikan.

### 8.3 Release readiness

PM mengonsolidasikan candidate revision, task yang diterima, scope yang tidak termasuk, AC/QA/UAT evidence, unresolved defects, dependency dan release notes. Architect menilai compatibility dan dampak teknis; QA memberi disposition atas exact candidate; DevSecOps menilai operational readiness dan menyediakan deployment plan. Lead menyajikan keputusan yang mudah dipahami: siap, siap dengan kondisi yang perlu disetujui, atau terblokir. Defect atau gate wajib yang gagal tidak boleh disembunyikan. PO memutuskan sesuai batas governance; waiver hanya jika diperbolehkan oleh project dan tercatat.

| Kondisi project | Hal yang harus dibuktikan sebelum release |
|---|---|
| Aplikasi existing | Compatibility versi/kontrak dan data, migration plan, regression terhadap baseline yang dirilis, dampak downtime, backup/restore dan rollback/forward fix yang layak |
| Aplikasi baru | Baseline environment, provisioning/installation procedure, configuration, security defaults, test data, health check, initial deployment, monitoring dan ownership operasional |
| Perubahan kecil | Fokus test dan impact assessment sesuai scope; gunakan strategi deployment yang sederhana jika aman |
| Perubahan besar / critical | Rehearsal pada environment yang diizinkan, dependency dan data compatibility, staged rollout/blue-green/canary jika layak, observability, abort criteria dan recovery evidence |

Tidak ada release hanya berdasarkan selesainya coding. G7 wajib sebelum production operation. Setelah deployment, jalankan smoke checks, verifikasi versi/health, fungsi bisnis kritikal, data integrity dan monitoring sesuai release plan. Bila gagal, hentikan rollout, ikuti runbook yang diotorisasi, eskalasi ke PO/incident owner dan lakukan recovery hanya dalam izin yang diberikan. PM memperbarui tracker sesuai hasil aktual, bukan menyatakan release berhasil sebelum verifikasi.

## 9. Exit plan: jika pekerjaan, agent atau sistem tidak sesuai

Exit plan harus tersedia sejak awal work unit. Tujuannya menjaga pekerjaan, data, keputusan dan kemampuan melanjutkan, tanpa lock-in. Exit bukan selalu menghapus; pilih tindakan terkecil yang memenuhi kebutuhan.

| Skenario | Tindakan aman | Yang tetap dipertahankan |
|---|---|---|
| Output role belum sesuai | Revisi temuan terarah, ubah assignment atau ganti agent setelah checkpoint; PO dapat menolak output | Requirement/AC yang sah, design/contract revision, finding history |
| Agent berhenti, terkena limit atau kualitas buruk | Pause, hentikan/rekonsiliasi write ownership, pilih replacement, handoff dan verifikasi baseline | Source changes, approval, actual test evidence, task ID |
| PO menghentikan feature/sprint | Freeze pekerjaan baru, rekonsiliasi task, unaccepted changes dan dependency; putuskan retain, revert atau defer | Accepted work dan decision record; jangan menghapus source tanpa izin |
| Deployment tidak siap atau gagal | Tahan release atau abort rollout; jalankan rencana rollback/forward fix yang disetujui; verifikasi data dan health | Baseline release, backup, incident evidence, recovery record |
| Provider atau orchestration tidak cocok | Hentikan dispatch baru, close/pause assignments, ekspor handoff dan approval yang diperlukan, lepas integrasi, gunakan agent/provider lain atau manusia | Repository, canonical docs, tracker, design, release evidence, kredensial provider dan native history sesuai keputusan PO |
| Seluruh dynamic orchestration tidak dipakai lagi | Pensiunkan komponen orchestration setelah memastikan tidak ada pekerjaan atau dependency aktif; hapus hanya komponen yang dimiliki dan tidak diperlukan | Seluruh project, riwayat Git, accepted decisions, artifacts, akun/provider yang tetap dipakai |

### 9.1 Checklist penutupan / pindah sistem

- [ ] Tidak ada writer atau dispatch yang tidak diketahui statusnya; assignment aktif diselesaikan, dipause atau ditransfer dengan next owner.
- [ ] Accepted work, uncommitted changes, exact revision, approval, AC, design, decision dan evidence yang wajib disimpan sudah berada di lokasi otoritatif; tidak bergantung pada chat history saja.
- [ ] Pending task, QA blocker, release/incident risk dan ownership tercatat; tracker mencerminkan keadaan aktual jika akses dan izin tersedia.
- [ ] Identifikasi config, integration, launcher, state, log dan data yang khusus milik orchestration; pisahkan dari provider authentication, project dan canonical rules. Jangan menghapus folder induk yang masih punya dependency.
- [ ] PO menyetujui daftar yang dipensiunkan/dihapus serta cara recovery bila perlu. Pencabutan akun/token, uninstall provider, dan perubahan production merupakan tindakan terpisah.
- [ ] Setelah cleanup, pastikan repository dan workflow manual/single-agent tetap bisa dipakai; tidak ada layanan, autorun, permission grant atau integrasi sisa yang tidak diperlukan dari komponen yang dilepas.

Standar ini tidak menentukan command uninstall karena implementasi tools berada di luar scope. Sistem yang kelak dipilih harus memiliki inventory perubahan, cara menonaktifkan, rollback dan uninstall terdokumentasi sebelum digunakan untuk pekerjaan production. Jangan membangun komponen yang tidak dapat dipisahkan dari project tanpa kehilangan bukti penting.

## 10. Acceptance criteria untuk penerapan standar ini

Kriteria berikut digunakan saat mengevaluasi tool/workflow implementation kemudian. Dokumen ini menetapkan target perilaku, bukan klaim bahwa sistem saat ini sudah lulus. Semua status awal adalah `NOT_RUN` sampai pengujian relevan dilakukan.

| ID | Kriteria penerimaan yang dapat diamati |
|---|---|
| AC-SDLC-01 | Dari objective bahasa natural, Lead mengembalikan understanding yang benar dan menahan handoff PM sampai approval G1 tercatat. |
| AC-SDLC-02 | PM membuat rencana ber-ID, AC teruji, sprint/task dependency dan exclusions; tidak mulai desain scope yang belum disetujui dan tidak melakukan write tracker tanpa izin. |
| AC-SDLC-03 | Designer menghasilkan reviewable revision sesuai scope; permintaan revisi diproses hingga approval G3; PM merekonsiliasi desain dan G4 dicatat. |
| AC-SDLC-04 | Architect mengeluarkan contract dengan security/compatibility dan AC mapping; Engineer tidak mulai coding sebelum G5 dan implementation authorization terpenuhi. |
| AC-SDLC-05 | Engineer menyelesaikan increment dan developer checks, menyerahkan bukti per task; QA independen memeriksa exact revision dan mengembalikan defect untuk retest. |
| AC-SDLC-06 | PO dapat melakukan manual UAT dan approve/revise; status task diterima hanya setelah gate yang berlaku terpenuhi; tracker write tunduk pada otorisasi. |
| AC-SDLC-07 | Kandidat release memiliki impact assessment, operational plan, rollback/recovery dan evidence; deployment yang tidak diizinkan ditolak; hasil release diverifikasi. |
| AC-SDLC-08 | Agent yang diberi assignment terus bekerja sampai deliverable lengkap dan handoff diterima, atau pause sah dengan checkpoint, alasan dan next owner; status progres tidak menutup assignment. |
| AC-SDLC-09 | Pada session yang sama role dapat diaktifkan/diganti dengan bahasa natural, memuat kontrak dan skill yang tepat; tidak ada role yang terikat akun atau provider. |
| AC-SDLC-10 | Dua atau lebih agent dapat bekerja sesuai dependency, saling handoff dan replace tanpa duplicate dispatch atau overlapping write; satu agent dapat menjalankan tahapan berurutan tanpa memalsukan independent QA. |
| AC-SDLC-11 | Setiap provider/profile yang dinyatakan eligible sebagai Lead mampu menjalankan koordinasi yang didukung tanpa bergantung pada provider tertentu; limitation dilaporkan dan tidak ada bypass security. |
| AC-SDLC-12 | Workflow yang sama digunakan pada Lifecycle dan project lain dengan governance yang benar; tidak terjadi cross-project assignment, data atau session contamination. |
| AC-SDLC-13 | Pergantian provider, penghentian feature, dan uninstall orchestration mempertahankan project, accepted evidence, handoff, akses provider yang masih dipakai, dan jalur manual untuk melanjutkan. |
| AC-SDLC-14 | Aktivasi skill selektif berdasarkan task, mandatory skill dan izin; tidak ada instalasi otomatis atau pembacaan context yang tidak relevan. |

## 11. Contoh penggunaan nyata

**Mulai project/feature:** “Kamu jadi Lead untuk Inventory. Saya mau membuat fitur stock opname. Jalankan flow SDLC kita; gunakan agent yang diperlukan. Saya mau approve setiap gate.” Lead mulai dari G1, tidak coding langsung.

**Memilih role advisory:** “Sesi ini jadi UI/UX, review halaman stock opname.” Agent memuat kontrak dan skill desain, memberikan review, dan tidak memperoleh izin mengubah source secara otomatis.

**Mulai formal task:** “Approve G5 untuk INV-S1-T03 dan izinkan implementasi sesuai scope dev. Lanjutkan sampai siap QA.” Engineer bekerja sampai output dan handoff lengkap; Lead mengoordinasikan QA tanpa PO harus mengulangi brief.

**Review atau revisi:** “Desain r3 belum sesuai bagian filter. Perbaiki itu saja.” Designer merevisi sesuai scope, PM menjaga AC, PO review ulang revision baru.

**Ganti agent:** “Agent ini terkena limit, pindahkan task ke agent lain.” Lead checkpoint, memastikan ownership aman, dan mengirim handoff ke pengganti yang memenuhi syarat.

**Single-agent:** “Saya pakai satu agent dulu. Jalankan role secara berurutan sampai gate yang membutuhkan keputusan saya.” Agent tetap mengikuti stage, approval dan bukti yang sama; independent QA yang wajib ditahan bila belum tersedia.

**Exit:** “Stop feature ini dan rapikan pekerjaan. Jangan hapus project atau accepted changes.” Lead menghentikan dispatch, rekonsiliasi state, menyajikan exit plan spesifik, dan meminta keputusan terhadap perubahan yang belum diterima.

## 12. Status, penyelarasan existing dan keputusan sebelum adopsi

Dokumen ini disusun dari kebutuhan yang disampaikan PO dan diperiksa terhadap role/assignment/orchestration contracts pada ZIP `.local-agents` yang disediakan. ZIP berisi enam core role, specialist focuses, register, prosedur handoff, persistence/recovery dan integrasi runtime. Yang diadopsi: role tidak terikat akun, tiga mode, scope/approval, satu accountable next owner, recovery, skill discovery dan independent QA. Yang diusulkan untuk diselaraskan: Lead sebagai penerjemah kebutuhan; PM menangani planning/delivery/tracker; alur PM reconciliation setelah visual approval; DevSecOps sebagai fungsi operasional eksplisit; completion-driven execution; exit plan universal. Kontrak canonical lengkap dan isi seluruh repository tidak berada di ZIP ini, sehingga kesesuaian final dengan canonical standards belum dapat dinyatakan.

**Keputusan desain yang diminta persetujuan PO:**

1. Tujuh fungsi role dan pembagian authority, termasuk PM gabungan product/delivery dan fungsi DevSecOps terpisah, tanpa binding ke akun.
2. G1–G7 sebagai model approval, termasuk G4 rekonsiliasi dan pemisahan approval dari izin operasi sensitif.
3. Definition of done berbasis evidence dan completion-driven execution; pause sah tidak berarti menyerah atau assignment selesai.
4. Single-agent mode tetap menjalankan SDLC, dengan hold independent QA bila diwajibkan dan tidak ada reviewer yang memenuhi syarat.
5. Exit plan serta kriteria AC-SDLC-01–14 sebagai syarat evaluasi sebelum cutover atau penggunaan production.
6. Pola tracker pada 7.5 (status mengikuti gate, subtask hanya Decision/Design/Runtime/Web) sebagai standar semua project.

**Validasi dokumen:** self-review atas konsistensi flow, tanggung jawab, stop condition, approval, QA, recovery dan exit; bukan pengujian independen atau validasi tool. PO menyetujui standar ini pada 20 Desember 2026. Setelah persetujuan, lakukan penyelarasan terhadap canonical governance per project dan validasi implementasi secara terpisah. Tidak ada otorisasi setup, instalasi, migrasi, cleanup, coding, perubahan tracker, atau deployment yang diberikan oleh dokumen ini sendiri.
