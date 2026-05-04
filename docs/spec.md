# Project: Re-former (Forms)

## 🎯 Target

打造一個名為 `re-former` 的 Rails 應用程式，透過手刻 HTML form 與使用 `form_with` helper 的對比，深入理解 Rails 表單的底層機制、CSRF 防護、params 巢狀結構與 Strong Parameters 的運作方式，最終實作出可以建立與編輯使用者的完整功能。

---

## 📋 Spec

### 1. 專案初始化

- [ ] 建立新的 Rails app，命名為 `re-former`
- [ ] 在 GitHub 建立新 repo 並連接 remote
- [ ] 初始化 commit 並 push
- [ ] 修改 README，加入專案說明（例如：「This is part of the Forms Project in The Odin Project's Ruby on Rails Curriculum」）

### 2. Model 與 Database

- [ ] 建立 `User` model，包含三個欄位：
  - `username` (string)
  - `email` (string)
  - `password` (string)
- [ ] 執行 migration
- [ ] 在 model 中為三個欄位加上 presence validation

### 3. Routes 與 Controller

- [ ] 在 `routes.rb` 中設定 `resources :users`，初期僅開放 `only: [:new, :create]`
- [ ] 建立 `UsersController`
- [ ] 撰寫空的 `#new` 與 `#create` action
- [ ] 建立 `app/views/users/new.html.erb`
- [ ] 啟動 server，確認 `http://localhost:3000/users/new` 可正常訪問

### 4. 階段一：純 HTML 手刻表單

- [ ] 在 `new.html.erb` 中以純 HTML 撰寫表單（不使用任何 Rails helper）
- [ ] `<form>` 標籤需指定：
  - `action`（依 `rails routes` 提供的路徑）
  - `method`
  - `accept-charset="UTF-8"`
- [ ] 為 `username`、`email`、`password` 建立對應的 `<input>`
  - `password` 欄位需使用 `type="password"`
  - 每個 input 都要設定 `name` 屬性
- [ ] 為每個 input 建立對應的 `<label>`
- [ ] 加上 `data-turbo="false"` 屬性以暫時關閉 Turbo
- [ ] 在 DevTools Network tab 比較有無 `data-turbo="false"` 的 request 差異
- [ ] 故意先不加 CSRF token，提交後確認出現 `ActionController::InvalidAuthenticityToken` 錯誤
- [ ] 加入 CSRF token 隱藏欄位：
```erb
  <input type="hidden" name="authenticity_token" value="<%= form_authenticity_token %>">
```
- [ ] 確認表單可成功提交，並從 server log 觀察到 parameters 與 token

### 5. 階段二：Controller 處理 + Strong Parameters

- [ ] 在 `#create` 中先用最直接的方式建立 user：
```ruby
  @user = User.new(username: params[:username], email: params[:email], password: params[:password])
```
- [ ] 加入儲存邏輯：
  - 成功 → `redirect_to new_user_path`
  - 失敗 → `render :new, status: :unprocessable_entity`
- [ ] 修改表單的 `name` 屬性，改為巢狀格式：
  - `user[username]`、`user[email]`、`user[password]`
- [ ] 確認 server log 中的 params 變成 `"user" => { ... }` 巢狀結構
- [ ] 在 controller 底部撰寫 private method `user_params`，使用 `params.expect`（或 `params.require.permit`）允許指定欄位
- [ ] 將 `User.new` 改為使用 `user_params`
- [ ] 測試表單可正常建立 user

### 6. 階段三：改用 `form_with` helper

- [ ] 修改 `#new` action，建立 `@user = User.new` 並傳給 view
- [ ] 將原本的 HTML form 註解保留（以便對照）
- [ ] 用 `form_with model: @user` 改寫表單
- [ ] 移除手動加入的 `authenticity_token`（`form_with` 會自動處理）
- [ ] 使用 form builder 的方法產生欄位（`form.text_field`、`form.email_field`、`form.password_field` 等）
- [ ] 為欄位加入額外選項：
  - `placeholder`（例如 email 欄位填入 `example@example.com`）
  - 自訂 label 文字
  - 預填的 `value`

### 7. 階段四：Turbo 與 CSRF 驗證

- [ ] 移除 form 上的 `data-turbo="false"`，重新啟用 Turbo
- [ ] 移除手動加入的 CSRF hidden input，提交表單，確認仍可正常運作
- [ ] 在 `application.html.erb` 中找到 `<%= csrf_meta_tags %>`（CSRF token 的真正來源）
- [ ] 暫時移除 `csrf_meta_tags`，提交表單，確認重新出現 CSRF error
- [ ] 確認後將 `csrf_meta_tags` 復原

### 8. 階段五：Edit 功能

- [ ] 修改 routes，加入 `:edit` 與 `:update`
- [ ] 在 controller 中實作 `#edit` 與 `#update` action
  - `#edit` 需透過 `params[:id]` 找到對應的 user
- [ ] 建立 `app/views/users/edit.html.erb`，將 `form_with` 表單複製過來
- [ ] 確認 `form_with` 能自動判斷是新增或編輯（觀察生成的 HTML，找出隱藏的 `_method` 欄位）
- [ ] 透過「View Source」確認 edit form 中：
  - `method` 為 POST
  - 隱藏欄位包含 `_method=patch`
- [ ] 在表單頂部加入驗證錯誤訊息顯示區塊：
```erb
  <% if @user.errors.any? %>
    <div id="error_explanation">
      <h2><%= pluralize(@user.errors.count, "error") %> prohibited this user from being saved:</h2>
      <ul>
        <% @user.errors.full_messages.each do |msg| %>
          <li><%= msg %></li>
        <% end %>
      </ul>
    </div>
  <% end %>
```

### 9. 收尾

- [ ] commit 所有變更
- [ ] push 到 GitHub

---

## ✅ Definition of Done

- 可以在 `/users/new` 透過表單建立新使用者
- 可以在 `/users/:id/edit` 編輯既有使用者
- 表單驗證失敗時，畫面會列出所有錯誤訊息且保留已輸入的內容
- CSRF 防護正確運作（移除 token 會出現錯誤、保留 token 可正常送出）
- 程式碼已 push 至 GitHub