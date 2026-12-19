# タスク管理（Tasks）

## 目次

- [進行中](#進行中)
    - [パッケージマネージャー移行（npm → pnpm）\[#62\](https://github.com/kojikawazu/nextjs-echo-blog-front-app-renew/issues/62)](#パッケージマネージャー移行npm--pnpm62httpsgithubcomkojikawazunextjs-echo-blog-front-app-renewissues62)
- [完了済み](#完了済み)
    - [セキュリティ対応](#セキュリティ対応)
    - [基本機能](#基本機能)
    - [インフラ・デプロイ](#インフラデプロイ)
    - [テスト](#テスト)
    - [ドキュメント](#ドキュメント)
- [既知の課題](#既知の課題)
- [今後の改善候補](#今後の改善候補)

## 進行中

### モノレポ化（フロントを apps/front へ集約）

- [x] pnpm ワークスペース化（ルート `package.json` + `pnpm-workspace.yaml` の `packages: [apps/*, packages/*]`）
- [x] アプリ一式を `apps/front/` へ移動（`git mv` で履歴保持）・パッケージ名 `frontend` → `front`
- [x] `Dockerfile` をワークスペース対応に書き換え（context=ルート、runner は両 node_modules を COPY）
- [x] GitHub Actions 3ファイル更新（`paths` フィルタ・`--filter front`・`.env(.test)` 生成先・artifact パス）
- [x] `.gitignore` / `.dockerignore` のパス調整、ドキュメント更新
- [ ] 動作確認（ローカル build/test/e2e 済み・Docker ビルドは CI で検証）・PR作成

### パッケージマネージャー移行（npm → pnpm）[#62](https://github.com/kojikawazu/nextjs-echo-blog-front-app-renew/issues/62)

- [x] GitHub issue作成
- [x] ブランチ作成（`chore/migrate-npm-to-pnpm`）
- [x] ドキュメント更新（CLAUDE.md）
- [x] `pnpm-lock.yaml` 生成（`pnpm import`）・`package-lock.json` 削除
- [x] `Dockerfile` 修正
- [x] GitHub Actions ワークフロー修正（3ファイル）
- [ ] 動作確認・PR作成

## 完了済み

### セキュリティ対応

- [x] Dependabotアラート全16件の対応（2026-01-31）
  - Next.js 14 → 16 メジャーアップグレード
  - ESLint 8 → 9 メジャーアップグレード（フラットコンフィグ移行）
  - Node.js 18 → 20 移行
  - 動的ルートのparamsをPromise対応に修正
  - 詳細: `docs/security-report.md`

- [x] Dependabotアラート7件の対応（2026-03-21）
  - Next.js 16.1.6 → 16.2.1 アップグレード
  - minimatch 3.1.2 → 3.1.5 / 9.0.5 → 9.0.9 アップグレード
  - 詳細: `docs/security-alert-fix-2026-03-21.md`

- [x] Dependabotアラート3件の対応（2026-10-14・#152）
  - `postcss-selector-parser` 6.1.4 → 7.1.6（`pnpm.overrides`。Tailwind の生成 CSS が変わらないことを確認）
  - `braces`・`sprintf-js` は修正版がなく、本番の実行時に読み込まれないためリスクを受容して dismiss
  - 詳細: `docs/06-security-specification.md`「8. 依存パッケージの脆弱性」

- [x] Dependabotアラート29件の対応（2026-11-21・#167）
  - Next.js 16.4.0 → 16.4.6（`use cache` / Image Optimization の RCE 2 件ほか）
  - zod 3.25.76 → 4.6.7 メジャーアップグレード（3.x に修正版なし）。zod v4 対応のため `@hookform/resolvers` 3 → 5。`eslint-plugin-react-hooks` 経由の zod@3 も `pnpm.overrides`（`zod@3`）で 4 系へ寄せた
  - vitest 4.1.11 → 4.1.12（`@vitest/mocker`）、vite 8.1.5 → 8.3.8（直接 devDependency として明示）
  - undici 7.30.0 → 7.30.2 / 8.11.2 → 8.13.1（`pnpm.overrides`）

- [x] Dependabotアラート7件の対応（2026-12-19・#171）
  - cross-spawn 7.0.6 → 7.1.2、protobufjs 7.6.5 → 7.6.6（`pnpm.overrides`）
  - glob 10.5.0 → 14.0.9（`pnpm.overrides`。13 系は `minimatch@10` に依存し、別の脆弱性も残るため 14 系にした）
  - minimatch 9.0.9 / 10.2.5 → 11.0.12（`typescript-eslint` 8.65.0 → 8.75.0 と glob の更新で経路ごと解消）
  - `pnpm audit` にのみ出ていた semver も更新（6.3.1 → 6.3.2 / 7.8.5 → 7.8.6）

- [x] バックエンドAPI露出対策（2026-03-19）
  - BFFプロキシ（Next.js Route Handlers）の導入
  - `NEXT_PUBLIC_BACKEND_API_URL` → `BACKEND_API_URL`（サーバーサイド専用に変更）
  - GitHubプロキシのセキュリティ強化（オーナーホワイトリスト、fail-closed設計）
  - シークレットをGCP Secret Managerに移行
  - E2Eモックの追従
  - CI/CD・Terraform・ドキュメント更新
  - 詳細: `docs/security-api-proxy-report.md`

- [x] BFF からバックエンドへ ID トークンとクライアント IP を付けて呼ぶ（#149 / バックエンド #146）
  - バックエンドを BFF のサービスアカウントからのみ呼べる非公開の Cloud Run にするため、`proxyToBackend` が Cloud Run 上でメタデータサーバーの ID トークンを `Authorization` に付ける（期限 5 分前までキャッシュ・取得失敗時は 500）
  - `X-Forwarded-For` の右端を `X-Client-IP` で転送し、バックエンドのレートリミットを利用者単位にする
  - 切り替え順: 本対応のデプロイ → バックエンドの `roles/run.invoker` 付与 → バックエンドの非公開化

### 基本機能

- [x] ブログ一覧表示（検索、フィルタ、ソート、ページネーション）
- [x] ブログ詳細表示（GitHub Markdownレンダリング）
- [x] ユーザー認証（ログイン/ログアウト）
- [ ] 新規登録（UIのみ実装、バックエンドAPI未連携）
- [x] 記事CRUD（作成/読取/更新/削除）
- [x] いいね機能（訪問者ID方式）
- [x] コメント機能（ゲスト投稿）
- [ ] コメントリプライ機能（型定義のみ、UI・API送信は未実装）
- [x] サイドバー（カテゴリ、人気記事、タグ）

### インフラ・デプロイ

- [x] Docker化（マルチステージビルド）
- [x] GitHub Actions CI/CD
- [x] Google Cloud Run デプロイ
- [x] Cloudflare導入
- [x] Terraform構成管理
- [x] 古いイメージの削除をワークフローから Artifact Registry のクリーンアップポリシーへ移行（2026-11-21・#169）
  - ubuntu-26.04 のランナーで `docker push` が OCI の親マニフェスト＋子マニフェストを上げるようになり、ワークフローの「6 件目以降を削除」が子の削除で失敗していた
  - `terraform/gcr.tf` に DELETE（タグなし）＋ KEEP（新しい 5 件）を定義し、ワークフローの「Cleanup old images」ステップを削除

### テスト

- [x] Playwright E2Eテスト環境構築
- [x] ユニットテスト環境構築（Vitest + @testing-library）
- [x] スキーマのユニットテスト（authSchema, blogSchema, blogCommentSchema）
- [x] カスタムフックのユニットテスト（useComments, useDebounce, useLikeBlog）
- [x] API通信関数のユニットテスト（fetchBlogs: ソート/フィルタ/変換/異常系）
- [x] `fetchBlogs` の newest ソート精度修正（日付整形をソート後に移し、同日内の時刻順を保持）
- [x] レイアウトテスト（Header、Footer）
- [x] 認証テスト（ログイン）
- [x] ブログホームテスト（一覧、検索、ページネーション、サイドバー）
- [x] ブログ詳細テスト（表示、コメント）
- [x] ブログ作成テスト
- [x] ブログ編集・削除テスト
- [x] ユニットテストを `tests/` に集約（`src/**/__tests__/` から移設・`.claude/rules/testing.md` 準拠）。ソースツリー鏡写し（`tests/schema/` `tests/hooks/` `tests/lib/api/` `tests/api/github/markdown/`）。相対 import を `@/` エイリアスへ変更、`eslint.config.mjs` の免除 glob に `tests/**` を追加
- [x] ユニットテストの異常系拡充（正常系 20 : 異常系〈準正常+異常〉40 ≒ 1:2 に到達）。スキーマ 3 種へ型不一致・null・非オブジェクトの異常系、`fetchBlogs` へ JSON パース失敗、`useComments` へ mutation 失敗を追加（計 48→60 件）
- [x] インテグレーションテスト（IT）基盤の導入（`tests-it/` + `vitest.config.it.ts` + `pnpm test:it`）。testcontainers で実 Go バックエンド + 実 PostgreSQL を起動し、BFF Route Handler を in-process 検証（UT=mock / IT=testcontainers、バックエンド repo の方針と対）。バックエンドの `Dockerfile` / `schema.sql` / `seed.sql` を再利用。**ローカル（レジストリ接続あり）で `pnpm test:it` グリーン確認済み**
- [x] IT 異常系の拡充（14→19 ケース、正常6 : 異常系13 ≒ 1:2）。`auth.it.test.ts` を追加（auth-check 未認証/不正トークン→200+null の BFF 正規化・login 空/不正メール→400・誤認証→401）
- [x] IT の CI 導入（専用ワークフロー `it-test.yml`・`workflow_dispatch` + nightly）。バックエンドは別 repo（public）を checkout し testcontainers がビルド。`BACKEND_IMAGE` 指定で Artifact Registry の pinned image へ切替可能

### ドキュメント

- [x] CLAUDE.md 作成
- [x] README.md 作成
- [x] 仕様書一式作成（01〜11）

## 既知の課題

- [ ] 新規登録（`/register`）のバックエンドAPI連携が未実装（UIのみスタブ）
- [ ] コメントのリプライ機能が未実装（型定義の `parent_id` のみ存在、UI・API送信なし）
- [ ] フィルタ・検索・ソート変更時にページが1にリセットされない
- [ ] サイドバーの人気記事の算出元がページによって異なる（ホーム`/`は現在ページのブログデータから算出、その他ページは `/api/blogs/popular/:count` から全体TOP5を取得）。一貫性に欠ける
- [ ] ブログ作成/編集フォームのZodスキーマが全フィールド `optional()` で、必須チェックがHTML `required` 属性依存
- [ ] 訪問者IDの生成結果がフロント側で永続化されていない（バックエンドCookie依存の可能性）
- [x] ~~最後のいいねを解除してもいいね済み表示（青）のまま残る~~（#17）→ backend がいいね 0 件で `null` を返し、`fetchLikedBlogs` の `data.map` が TypeError → TanStack Query が直前の一覧を保持していた。BFF（`api/blog-likes/route.ts`）で `null` → `[]` に正規化し、`fetchLikedBlogs` は `schemas/blogLikes.ts` で検証。UT / IT（実バックエンド）/ E2E で回帰を固定。※ バックエンド側で空配列を返す修正は別リポジトリで検討
- [x] ~~ユニットテスト 8 件が `.claude/rules/testing.md` の配置ルールに未追従~~ → `apps/front/tests/`（ソースツリー鏡写し）へ移設済み。`vitest.config.ts` は既定 include で `tests/` を自動検出するため変更不要、`eslint.config.mjs` の免除 glob と `docs/09` ツリーは更新済み

## 既知の課題（IT・型）

- [x] ~~IT のグリーン実行環境~~ → ローカル（レジストリ接続あり）で `pnpm test:it` グリーン確認済み（19 件 pass）。
- [x] ~~IT の CI 導入~~ → 専用ワークフロー `it-test.yml`（`workflow_dispatch` + nightly、sibling checkout + build）を追加。※ nightly 初回実行での通過確認は運用で行う。
- [x] ~~IT 異常系の追加~~ → `auth.it.test.ts`（5 ケース）を追加し 14→19 ケース（≒ 1:2）。
- [ ] **`tsc --noEmit` の型エラー解消**: `tests/hooks/useLikeBlog.test.ts` の `mockResolvedValue(undefined)` が `Promise<string>` と不整合（7 件）。CI は vitest（esbuild）実行のため顕在化していないが、型チェックを CI に加える場合は要修正。
- [ ] **IT のさらなる異常系**（任意）: コメント不在時の挙動（404/空配列）・popular の境界値など、実挙動を観察しつつ追加余地あり。

## 今後の改善候補

- [ ] ESLint で warn に留めている React Hooks 警告の解消（挙動確認しつつ対応）:
  - `react-hooks/set-state-in-effect`（`hooks/useBlogMarkdown.ts`・async フェッチ前の loading セット。#130 で `BlogPost.tsx` から移設）
  - `react-hooks/exhaustive-deps`（`EditPost.tsx` の `isLoading`・`Home.tsx` の `setGlobalData`）
- [ ] ユニットテストのカバレッジ拡充（現在はスキーマ・カスタムフックのみ。コンポーネント等へ拡大）
- [ ] SSR / SSGの活用（現在は全ページCSR）
- [ ] **定数配置の移行**（`.claude/rules/typescript.md`「定数の配置」の移行目標）: 現在は `utils/const/constants.ts` の `COMMON_CONSTANTS` 1 オブジェクトに全ドメインを集約し `as const` も未付与。ドメイン単位のファイル分割 + `as const` 付与へ段階移行する。`as const` を付けると `BLOG_LIST.POPULAR` 等がリテラル型に固定され、union の導出・補完が効くようになる
- [ ] **型定義の `type` 統一**（`.claude/rules/typescript.md`「type vs interface」の移行目標）: `types/blogs.ts` `types/users.ts` と各コンポーネントの props（`BlogCardProps` 等）が `interface` で定義されている。class 契約・宣言マージのいずれにも該当しないため `type` へ寄せる。新規追加分は `type` を使う
- [ ] **API アクセス層の `repositories/` 切り出し**（`.claude/rules/frontend.md`「関心別にディレクトリを切る」の移行目標）: 現在 API 通信関数は `lib/api/` に置かれている。`lib/` を「通信を持たない純粋ユーティリティ」に限定し、`fetch` を含む関数は `src/app/repositories/` へドメイン単位で移す
- [ ] **スキーマディレクトリの複数形化**（`.claude/rules/typescript.md`「スキーマの配置」の移行目標）: 単数形 `schema/` + `xxxSchema.ts` 命名を `schemas/blogs.ts` `schemas/users.ts` のようにドメイン単位へ改名する。導出型は `z.infer` を各スキーマファイルから `export` し、`types/` に手書きで再定義しない
- [ ] **状態・ロジック層のコメント拡充**（`.claude/rules/jsdoc.md`「状態・ロジック層のコメント」）: Zustand ストアの型（`AuthState` / `BlogState` / `CommentState`）と Context value の各メンバーにコメントが未付与。型メンバー単位で「いつ変わるか・空値の意味・副作用の有無」を補う
- [x] **`components/` からの API アクセス層直呼びの解消**（#130）（`.claude/rules/frontend.md`「レイヤ依存の一方向ルール」の移行目標）: `components/home/Home.tsx` `components/blogs/BlogPost.tsx` `NewPost.tsx` `EditPost.tsx` が `lib/api/` を直接 import している。データ取得を `hooks/` へ寄せ、コンポーネントは UI 描画に専念させる（SSR / SSG 化とあわせて検討する） → `hooks/` に `useBlogs` `useBlog` `useBlogMarkdown` `useCreateBlog` `useUpdateBlog` `useDeleteBlog` を追加して解消済み。SSR / SSG 化は CSR のまま別途検討（下記「SSR / SSGの活用」）
- [x] **`contexts/` からの直接 `fetch` の解消**（#129）（`.claude/rules/frontend.md`「関心別にディレクトリを切る」の移行目標）: `contexts/AuthContext.tsx`（認証チェック・ログイン・ログアウト）と `contexts/GlobalContext.tsx`（カテゴリ・タグ・人気記事）が `fetch` を直接呼んでおり、Cookie 転送・エラー処理が API アクセス層の外に散っている。`lib/api/`（移行後は `repositories/`）へ切り出す → `lib/api/auth/{fetchAuthUser,login,logout}.ts` と `lib/api/{fetchCategories,fetchTags,fetchPopularBlogs}.ts` へ切り出し済み。あわせて auth-check の `200 + null` を明示的に `null` へ正規化し、サイドバー取得に `response.ok` チェックを追加
- [x] **CI に型チェック・Lint を追加**（#128）（`.claude/rules/typescript.md`「ツール」の移行目標）: CI はテストのみを実行しており `tsc --noEmit` / `pnpm lint` / `format:check` が未実行。Next.js のビルドは型を検査せず通る経路があるため、型崩れが CI をすり抜ける
- [x] **秘匿ファイル混入の CI 検出**（#131）: `.gitignore` は未追跡ファイルにしか効かず、push 済みの秘匿ファイルは履歴に残る（対処はローテーションのみ）。判定を `scripts/check-secret-files.sh` に集約し、`.github/workflows/secret-scan.yml` で全 PR に常時実行。分類テスト `scripts/check-secret-files.test.sh` も CI で実行。※ ルールセットの必須チェックへの追加は GitHub 設定で別途行う
- [x] **E2E を外部環境から切り離す**（#147）: Dependabot の PR では Actions secrets が渡らず、E2E ジョブ冒頭の GCP 認証で全滅していた。認証は未使用だったため削除（最小権限）し、実バックエンドに依存していた smoke N-3 にいいね系モックを追加。secrets 空・`CI=1` で E2E 81 件パスを確認
- [ ] **GitHub Actions の Dependabot 導入**（#132）: Node 20 非推奨のため旧版アクション（`checkout@v3` / `google-github-actions/auth@v1` / `setup-gcloud@v1` 等）を更新する。`.github/dependabot.yml`（github-actions・週次・minor/patch はグループ化、major は個別 PR）を追加済み。残: Dependabot の更新 PR をレビュー・マージし、CI の Node 20 非推奨注記が消えたら完了
- [ ] **`typescript-eslint` の型情報ルール有効化**（同「ツール」）: 現在は `recommended`（型情報なし）のみ。`no-floating-promises` / `no-misused-promises` / `await-thenable` を有効にし、await 漏れを検出できるようにする（`eslint-config-prettier` の適用と CI での Lint 実行は #128 で対応済み）
- [ ] 画像アップロード機能
- [ ] ブログ記事のOGP設定
- [ ] アクセス解析の導入
- [ ] PWA対応
- [ ] ダークモード対応
- [ ] 利用規約・プライバシーポリシーページ（Footer内でコメントアウト中）
