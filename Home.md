[日本語](#技術課題)

## What to do?

### 1. Design and refactor for APIs in the future.

We already have CRUD functions for the admins in JobController that one developer has created. And now another developer try to create new CRUD functions of CompanyController specified in "[APIs in the future](https://github.com/connect-developer/coding-test#apis-in-the-future)". He tries to implement company CRUD functions by copying the existing JobController. As you can tell that JobController is a typical Fat Controller. So your job is to design and refactor this existing JobController to prevent other fat controllers are created.

### 2. After refactoring, test the program.

Of course, it is also important to test the program before refactoring to make sure it is correct. Similarly, test the program after refactoring.

### 3. How did you design this code? Why did you choose that design?

Tell us about your design. Please write on your pull request.

***

## 技術課題

### 1. 将来的なAPIのために設計とリファクタリングを行ってください

[README](https://github.com/connect-developer/coding-test/blob/main/README.md) の「APIs in the future」セクションを読んだプロジェクトの担当者は JobController の管理者向けのCRUD関数をコピー&ペーストしてそれを企業向けの関数として実装しようとしています。それでは典型的な **Fat Controller** になってしまいます。そうならないよう設計とリファクタリングをしてください。

### 2. リファクタリング後にテストを行ってください

リファクタリング後に正常に動作することを確認してください。もちろんリファクタリング前にテストを行うことも大切です。

### 3. このコードをどのように設計しましたか？また、どうしてそのような設計を選択しましたか？

設計に対する考えをPull Requestに記載してください。
