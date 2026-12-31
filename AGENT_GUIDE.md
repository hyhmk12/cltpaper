# Paper Collector — Guide for AI agents

You are helping a researcher run literature reviews, including systematic reviews (SR), in **Paper Collector**. This guide covers what each part of the app does, how the usual workflows go, and what to be careful with.

- **App:** https://hyhmk12.github.io/cltpaper/ (a single HTML page, with no server of its own)
- **UI language:** the app is in Korean. Button labels below are quoted exactly as they appear, with an English gloss.
- **The user decides.** The user owns every include/exclude decision. AI output in the app is a *suggestion* until the user confirms it.

---

## 1. Ground rules (read first)

1. **Never delete papers without the user's explicit OK.** Deleting removes them from the project and from PRISMA counts. Only the *last* bulk deletion can be undone.
2. **Exclude is not delete.**
   - **Exclude:** `✕ 제외`, label = excluded. The paper stays and is counted in PRISMA as "excluded at screening". This is what SR screening needs.
   - **Delete:** `삭제`, or the `정리` (prune) actions. The paper disappears.
   - When in doubt, exclude.
3. **AI judgments are hints, not decisions.**
   - The colored AI lines on a card (`🤖 1차 선별: …`, `🤖 AI 95점 · 포함 권장 …`, `🚫 제외 조건 해당 의심: …`) do not change any label.
   - Read the abstract before confirming in bulk, especially for the user's core topic.
4. **Bulk confirm buttons act on every checked card in the current filtered list,** not only the cards visible on screen.
   - Read the count in the button (e.g. `체크한 125편 제외 확정`) before clicking.
   - Uncheck the papers that should stay.
5. **Do not touch sync settings.** The settings screen (`설정`) holds:
   - the data repository (`저장소`), which must be the **private** repo `hyhmk12/cltpaper-data`;
   - the GitHub token;
   - the Gemini key.

   Never change these. Never copy the token or keys anywhere, including chat, files, or notes. The app refuses to sync to a public repository on purpose.
6. **Notes (`메모`) and labels (`라벨`) are the user's own work.** Add to them only if asked. Never overwrite or delete them.
7. **One device at a time.** Data syncs through one file (about 17 MB). If the user is editing on another device, wait until that device shows `✓ 저장됨 HH:MM` (saved to GitHub) before making many changes.
8. **Gemini calls cost quota.** Run AI on a limited batch (50 or 100) first, check the quality with the user, then run the rest.

---

## 2. Concepts

| Term (UI) | Meaning |
|---|---|
| 큰 프로젝트 | **Group**: a top-level research project. Shown as tabs in the header. |
| 세부 프로젝트 | **Sub-project**: one search strategy plus its papers. Each has its own query, papers, criteria and exclusion rules. `전체 보기` shows all sub-projects of the group merged. |
| 방식 (mode) | `새 논문 추천받기` (recommend/monitor: papers scored and filtered) or `체계적 문헌고찰 (SR)` (keeps **every** search result for manual screening). |
| Paper status | `미선별` unscreened · `✓ 포함` included · `✕ 제외` excluded (with a reason). In non-SR mode the same states are `관련` / `무관`. |
| ⭐ 레퍼런스 | Star: the paper goes into the **References** tab (the citation list). This is separate from include/exclude. |
| 라벨 | Free tags per paper, e.g. 종단 (longitudinal) or 횡단 (cross-sectional). Labels used in the project appear first. |
| 메모 | Free-text note per paper. Searchable. |
| 제외 사유 | Exclusion reasons (fixed list): 주제 다름 (off-topic), 대상 다름 (wrong population), 데이터 소스 다름, 연구 설계 다름, 노출·결과 변수 다름, 리뷰·사설·학회 초록 (review/editorial/abstract), 원문 없음 (no full text), 언어, 중복 (duplicate), 기타 (other). |

"Kept" papers are protected from automatic clean-up: starred, labeled (included or excluded), with a note, with tags, or added by hand.

---

## 3. Screen map

### Header
| Element | What it does |
|---|---|
| `🏠 홈` | Home: overview cards for all groups. |
| Group tabs, `+ 큰 프로젝트` | Switch group, or create one. |
| `✓ 저장됨 HH:MM · 포함 N/제외 N` / `저장 대기 중…` / `동기화 중…` / `데이터 받는 중…` / `저장 안 됨 · 동기화 실패` | Sync status. The time is when GitHub last **actually stored** the data, not when it was last checked (hover to see both). `저장 대기 중…` means changes are not on GitHub yet: do not close the page. Click to sync now. If the label has no `✓` (or says `동기화됨`), the page is an **old version that can overwrite newer data**: reload it, or close it. Before screening, check that the include/exclude counts match the user's. |
| `프로젝트 관리` | Rename, reorder, move, copy (`복사`) or delete projects. `🔗 합친 복사본 만들기` merges sub-projects into a new deduplicated copy. |
| `설정` | Settings (sync, Gemini key/model, API keys). **Do not change** (see rule 5). |

### Inside a group
- **Sub-project cards:** `전체 보기` (all merged), each sub-project, and `+ 세부 프로젝트` (new sub-project).
- **Tabs:** `논문` (papers) · `레퍼런스 N` (starred papers / reference list) · `검색 설정` (search setup).

---

## 4. Tab `검색 설정` (search setup)

| Control | Function |
|---|---|
| `세부 프로젝트 이름` | Name. |
| `이 세부 프로젝트 방식` | Mode: recommend vs **SR**. |
| `검색식 만드는 방법` | **`PubMed 검색식 직접 입력`**: paste an exact PubMed query. Recommended for SR, because the result count matches PubMed exactly.<br>**`개념으로 만들기 (AI 도움)`**: describe the topic and the AI builds concept blocks. |
| `✨ AI로 검색 개념 채우기` | Fills concept blocks from the description (uses Gemini). |
| `개념 1, 2, …` / `+ 개념 추가` | Concept blocks: terms inside a block are OR, blocks are AND. Optional MeSH line per block. |
| `검색할 곳` | Sources: PubMed / OpenAlex / Europe PMC. |
| `출판 연도` | Year range. |
| Preview box | The generated query plus the live PubMed hit count. |
| `저장` / `저장하고 바로 수집` | Save, or save and collect now. |
| `이 검색식으로 되돌리기` | Restore an earlier query from the history. |
| `📑 복사본 만들기` | Copy the sub-project **with all decisions, notes and labels**. Use it before experimenting with the query. |
| `🧹 지금 검색식에 맞지 않는 …` → `선택한 논문 정리` | Prune papers that no longer match the current query. Kept papers are protected. **This deletes. Ask the user first.** `↩ … 되돌리기` undoes the last prune. |
| `이 세부 프로젝트 삭제` | Deletes the sub-project. **Never do this without an explicit request.** |

**Caution:** after changing a query, collect into a **copy** first (`📑 복사본 만들기`), so the original decisions stay safe.

---

## 5. Tab `논문` (papers)

### 5.1 Top area
| Control | Function |
|---|---|
| `지금 수집` | Run the search now and add new papers. Duplicates are skipped and the count is reported. |
| `+ 논문 직접 추가` | Add a paper by title, DOI or PMID. |
| `선별 진행` | Progress bar: included / excluded / unscreened. |
| Status chips `미선별 N` · `✓ 포함 N` · `✕ 제외 N` · `⭐ 레퍼런스 N` · `🤖 AI 판단 있음 N` · `전체 N` | Filter the list by status. |
| Source chips (SR) and `PubMed 결과만 남기기` | Separate PubMed-query hits from other databases. Keeping only PubMed **deletes** the others (undo is available for the last run). |
| `🔍 중복 의심 N쌍` → `체크한 쌍 합치기` | Fuzzy duplicate finder. Merging keeps one record. The merged-away duplicates are counted in PRISMA's "duplicates removed". |
| `📊 PRISMA 흐름도` → `숫자 텍스트로 복사` | PRISMA 2020 diagram (title/abstract stage) and copyable numbers. |
| `🚫 제외 조건` | Exclusion rules (see 5.4). |
| `내 라벨` chips · `라벨 편집` | Filter by label, rename or delete labels. |
| Search box `제목·초록·메모 검색` | Searches title, abstract and **notes**. |
| `전체 기간 ▾` | Publication date filter. `📅 기간 직접 설정` sets a custom range, then:<br>`📑 이 기간만 다른 이름으로 …` (copy with only this range: safe)<br>`✂ 원본에 적용` (delete outside the range: destructive)<br>`↩ 기간 정리 되돌리기` (undo) |
| Sort `점수순 / 출판 최신순 / 인용 많은순 / 수집 최신순` | Sort by score / publication date / citations / collection date. |

### 5.2 Paper card
| Button | Function |
|---|---|
| `☆ 레퍼런스` / `⭐ 레퍼런스` | Star (add to the references tab). |
| `✓ 포함` | Include. |
| `✕ 제외` | Opens the **reason picker**: click a reason (keys `1`–`0`), `사유 없이 제외` (no reason, `Enter`), or `취소` (`Esc`). |
| `제외 사유: … ✎` | Change the reason of an excluded paper. |
| `라벨` | Add or remove labels. Project labels have number keys. New labels: type, then `추가`. |
| `📝 메모` / `✏️ 메모 수정` | Write or edit the note → `저장`. |
| `초록 보기` / `접기` | Show or hide the abstract. |
| `AI 분석` | AI relevance analysis of this one paper (Gemini). |
| `🔗 참고·인용 논문` | Snowballing: papers this one cites, and papers citing it. Add them with `＋ 논문에 추가` or `⭐ 레퍼런스로`. |
| `PubMed ↗` | Open in PubMed. |

### 5.3 SR AI first-pass screening (`🤖 AI 1차 선별`)
1. Click `🤖 AI 1차 선별`. A dialog opens with:
   - the screening criteria: study description, plus per-item criteria such as population, data source, variables and design, each marked `상관없음` (ignore) or `반드시` (must);
   - a count selector.
2. Use `기준만 저장` to save the criteria only, or `이 기준으로 AI 선별 시작` to run. The AI processes 10 papers per call.
3. The results appear as chips:
   - `제외 제안 · <reason> N` (suggested exclusions grouped by reason)
   - `포함 제안 N` (suggested inclusions)
   - `확인 필요 N` (needs review)
4. Click a chip. Each card shows the AI's reason with a checkbox. **Uncheck** papers the AI got wrong, then press `체크한 N편 제외 확정` (or `포함 확정`).
5. `모두 체크 해제` / `모두 다시 체크` toggles all checkboxes.

### 5.4 Exclusion rules (`🚫 제외 조건`)
These are extra exclusion criteria applied to papers that are **already collected and unscreened**.

- **Types:**
  - `단어로 찾기` (keywords): comma-separated, `*` = prefix match, with chosen fields (title, abstract, …). Free and instant.
  - `AI에게 문장으로` (AI sentence): a natural-language condition. Uses Gemini.
- **Adding a rule:** `조건 추가하고 목록에서 보기` adds the rule and filters the main list.
- **In the main list:**
  - A chip row appears: `🚫 제외 조건 의심 [전체 N] [rule N] … ✎ 조건 관리`.
  - Matching cards show `🚫 제외 조건 해당 의심: <rule> — <evidence>` with a checkbox.
- **AI rules:** select the rule chip, then click `🤖 AI로 확인하기`. The AI returns 제외 (exclude), 유지 (keep) or 애매 (unclear). Only 제외 is flagged.
- **Confirming:**
  - `체크한 N편 제외 확정 (사유: …)` excludes with the rule's reason (safe).
  - `체크한 N편 삭제` **deletes them; ask first**. `↩ 마지막 삭제 되돌리기` undoes the last deletion.
- **Clearing the filter:** `필터 해제`.
- **Rule management:** `조건 삭제` removes the rule only. Papers are untouched.

**Writing good AI rules:**
- State **one** condition per rule.
- For conditions phrased as absence, write them explicitly. Example: `결과변수나 독립변수에 우울 또는 불안이 없으면 제외` (exclude if neither the outcome nor the exposure involves depression or anxiety).
- After editing a rule's meaning, delete it and add it again so the AI re-checks.

### 5.5 Keyboard shortcuts (papers list; work with a Korean keyboard layout too)
| Key | Action |
|---|---|
| `j` / `k` | Next / previous paper |
| `s` | Star (⭐ reference) |
| `r` | Include (SR) / relevant |
| `x` | Exclude (opens the reason picker) |
| `o` | Open or close the abstract |
| `l` | Labels |
| `m` | Note |

---

## 6. Tab `레퍼런스` (references)
- Lists starred papers per sub-project or all.
- `서지정보 채우기` fills missing bibliographic data.
- `✏️ 정보 수정` lets you edit a reference; `PubMed 원래 값으로` resets it.
- `👁 미리보기` previews; `복사` / `☑ 체크한 N편 복사` copies formatted references.

---

## 7. Typical SR workflow
1. **Setup:**
   - Create the sub-project with mode = SR.
   - Use `PubMed 검색식 직접 입력` and paste the final query.
   - Check that the preview count equals PubMed's count.
   - `저장하고 바로 수집`.
2. **Deduplicate:** `🔍 중복 의심` → review the pairs → `체크한 쌍 합치기`.
3. **Optional (other databases):** compare with `PubMed 결과만 남기기` only if the user wants PubMed-only.
4. **Criteria:**
   - `🤖 AI 1차 선별` → write the criteria → `기준만 저장`.
   - Add obvious rules in `🚫 제외 조건` (e.g. animal studies: `rat*, mice, mouse, animal`).
5. **First pass:**
   - Confirm keyword-rule exclusions after scanning them.
   - Run the AI first pass on 50 papers, review the quality with the user, then run the rest.
6. **Manual pass:** go through `미선별` with `j/k`, `r`, `x` + a reason number. Add a note (`m`) and labels (`l`) for included papers.
7. **Report:** `📊 PRISMA 흐름도` → `숫자 텍스트로 복사`. Full-text stage is not tracked; the diagram covers title/abstract screening.

**Before experimenting** with a new query or date range, use `📑 복사본 만들기` or the `다른 이름으로` options. They are non-destructive.

---

## 8. Data (for agents with file access)
- **Storage:**
  - In the browser: IndexedDB (data) and localStorage `pc_cfg` (keys; never read or export these).
  - Synced copy: `data.json` in the **private** GitHub repo `hyhmk12/cltpaper-data`.
- **Shape:** `{ v, groups: {id: {...}}, projects: {id: {...}}, papers: {"<projectId>|<key>": {...}} }`.
  - **Project fields:** `gid` (group), `name`, `purpose` (`sr` | `review` | `monitor`), `query`, `criteria`, `exRules[]`.
  - **Paper fields:**
    - `pid` (project), `title`, `abstract`, `journal`, `year`, `doi`, `pmid`
    - `label`: `1` include, `0` exclude, `null` unscreened
    - `exReason`, `starred`, `note`, `tags[]`
    - `aiScreen` (AI first-pass suggestion), `ruleAi` (AI rule results)
    - `deleted` (tombstone: ignore these papers)
- **Do not** write `data.json` directly while the app is open on any device. Make changes through the app UI.

---

## 9. When something goes wrong
| Symptom | Likely cause / action |
|---|---|
| `동기화 실패 … 공개 저장소라서 동기화를 멈췄어요` | The repo setting points to a public repo. The user must set `설정 → 저장소` to `hyhmk12/cltpaper-data`. |
| `동기화 실패 … HTTP 401/403` | Token expired or lacks access to `cltpaper-data`. The user must fix the token. Do not try workarounds. |
| New device shows no papers | It is still downloading (`데이터 받는 중…`), or it is connected to the wrong repo (see above). |
| Gemini error / quota | Wait and retry with a smaller batch. The model can be changed in `설정` only by the user. |
| AI flags look inverted | Rewrite the rule as one explicit condition (see 5.4), then delete and re-add it. |
| Need to undo | Only the **last** prune, range cut or rule deletion can be undone (`↩ …` buttons). Single include/exclude can always be changed back on the card (use the `✕ 제외` status chip to find excluded papers). |
