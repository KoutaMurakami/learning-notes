# TypeScript 学習計画と進捗
> 作成日：2026-05-12　対象：エンジニア初心者
> 推奨エディタ：Cursor（AIと一緒に学べるため）

---

## TypeScript とは？

**TypeScript** は JavaScript に「型（かた）」という概念を追加した言語。

### JavaScript との違い

```javascript
// JavaScript（型がない）
let message = "こんにちは";
message = 123;  // 数字を入れても怒られない → バグの原因になる

// TypeScript（型がある）
let message: string = "こんにちは";
message = 123;  // エラー！「文字列型なのに数字は入れられません」と教えてくれる
```

### なぜ TypeScript を学ぶのか

| 理由 | 説明 |
|-----|------|
| バグを事前に防げる | 「型が違う」エラーをコードを実行する前に教えてくれる |
| 補完が強くなる | 変数に何が入っているか分かるので、エディタが的確な補完を出せる |
| 現場での需要が高い | 今のWeb開発では TypeScript がほぼ標準になっている |
| React・Next.js と相性がいい | 後で学ぶフレームワーク（枠組み）がTypeScriptを前提にしている |

**一言まとめ：TypeScript = JavaScript に「型チェック機能」を追加したもの**

---

## 学習の全体像

```
フェーズ1（1〜2週）  基本の型を覚える
    ↓
フェーズ2（3〜4週）  関数・オブジェクトに型をつける
    ↓
フェーズ3（5〜6週）  実際のアプリで TypeScript を使う
    ↓
フェーズ4（7週〜）   React / Next.js と組み合わせる
```

---

## フェーズ1：基本の型を覚える（1〜2週目）

**目標：** TypeScript の基本的な型を理解し、簡単なコードが書けるようになる

### チェックリスト

- [ ] TypeScript のセットアップが完了している
- [ ] 基本的な型（string・number・boolean）が使える
- [ ] 配列と型の組み合わせが使える
- [ ] any 型が何かを理解している（使い過ぎは NG）
- [ ] 簡単な演習ができた

### セットアップ手順

```bash
# 1. 作業フォルダを作る
mkdir typescript-practice
cd typescript-practice

# 2. Node.js の設定ファイルを作る
npm init -y

# 3. TypeScript をインストールする
npm install -D typescript ts-node

# 4. TypeScript の設定ファイルを作る
npx tsc --init

# 5. 最初のファイルを作る
# index.ts というファイルを作って下記を書く
```

```typescript
// index.ts
const message: string = "こんにちは TypeScript！";
console.log(message);
```

```bash
# 6. 実行する
npx ts-node index.ts
```

---

### 基本の型 一覧

```typescript
// 文字列（string）
let name: string = "村上光太";

// 数値（number）  整数・小数どちらもOK
let age: number = 25;
let height: number = 172.5;

// 真偽値（boolean）  true か false のどちらか
let isStudent: boolean = true;

// 配列（array）  同じ型のデータが並んだもの
let colors: string[] = ["赤", "青", "緑"];
let scores: number[] = [85, 92, 78];

// any（型チェックをしない）  使い過ぎ注意
let anything: any = "なんでも入る";
anything = 123;  // エラーにならない（型の恩恵がなくなる）
```

### 演習課題（フェーズ1）

```typescript
// 課題1：自己紹介を型付きで書いてみる
// 下記の変数に適切な型をつけてください

let myName = "村上光太";      // ← : ??? を追加
let myAge = 25;               // ← : ??? を追加
let isEngineering = true;     // ← : ??? を追加
let hobbies = ["読書", "旅行"]; // ← : ??? を追加

console.log(`名前：${myName}、年齢：${myAge}`);
```

---

## フェーズ2：関数・オブジェクトに型をつける（3〜4週目）

**目標：** 関数の引数・戻り値に型をつけられるようになる

### チェックリスト

- [ ] 関数の引数に型をつけられる
- [ ] 関数の戻り値に型をつけられる
- [ ] オブジェクト（複数の情報をまとめたもの）に型をつけられる
- [ ] interface（インターフェース）の書き方を理解している
- [ ] オプション（あってもなくてもいい）プロパティが使える
- [ ] 演習ができた

### 関数への型付け

```typescript
// 型なし（JavaScript）
function greet(name) {
  return "こんにちは、" + name + "さん";
}

// 型あり（TypeScript）
function greet(name: string): string {
  //                ↑入力の型    ↑出力の型
  return "こんにちは、" + name + "さん";
}

// 使い方
const result = greet("村上");    // OK
const result2 = greet(123);     // エラー！数字は渡せない
```

### オブジェクトへの型付け

```typescript
// interface（インターフェース）= オブジェクトの型の定義
// 「このオブジェクトにはこんな情報が入る」という設計図

interface User {
  name: string;
  age: number;
  isActive: boolean;
  email?: string;  // ? をつけるとあってもなくてもいい（オプション）
}

// 使い方
const user: User = {
  name: "村上光太",
  age: 25,
  isActive: true,
  // email はなくてもOK
};
```

### 演習課題（フェーズ2）

```typescript
// 課題1：商品データの型を作る
// 以下の interface を完成させてください

interface Product {
  // id（数値）
  // name（文字列）
  // price（数値）
  // inStock（在庫あり = true / なし = false）
  // description（説明文、なくてもいい）
}

// 課題2：商品の合計金額を計算する関数を書く
// function calcTotal(products: Product[]): number { ... }
```

---

## フェーズ3：実際のアプリで TypeScript を使う（5〜6週目）

**目標：** TypeScript を使った小さなアプリを1つ完成させる

### チェックリスト

- [ ] Union型（どちらかの型）が使える
- [ ] 型エイリアス（type）と interface の違いを理解している
- [ ] TypeScript を使った Todoアプリが作れる
- [ ] エラーメッセージが読めるようになってきた
- [ ] 作ったアプリを GitHub に push できた

### Union型（どちらかの型）

```typescript
// Union型 = AまたはBという型
type Status = "active" | "inactive" | "pending";
//                ↑        ↑           ↑
//             この3つの文字列しか入れられない

let userStatus: Status = "active";   // OK
let userStatus2: Status = "deleted"; // エラー！定義にない文字列
```

### TypeScript で Todo アプリ（課題）

```typescript
// Todo の型定義から始めてみよう

interface Todo {
  id: number;
  title: string;
  completed: boolean;
  createdAt: Date;  // 日付型
}

// やること：
// 1. Todo を追加する関数を書く
// 2. Todo を完了にする関数を書く
// 3. 未完了の Todo だけ取り出す関数を書く
```

---

## フェーズ4：React / Next.js と組み合わせる（7週目〜）

**目標：** 実際のWebアプリ開発で TypeScript を使えるようになる

### チェックリスト

- [ ] React コンポーネントに型をつけられる
- [ ] Props（コンポーネントに渡すデータ）の型が書ける
- [ ] useState（状態管理）に型をつけられる
- [ ] API から取得したデータに型をつけられる
- [ ] TypeScript を使った Next.js プロジェクトが作れる

> ※ フェーズ4はロードマップの2〜3ヶ月目と並行して取り組む

---

## 進捗記録表（作業のたびに更新）

| 日付 | 学習内容 | 時間 | メモ |
|-----|---------|------|------|
| - | - | - | - |

---

## つまずきやすいポイント集

### Q. any を使ってはいけないの？

使っても動くけど、型チェックが無効になるので TypeScript の恩恵がなくなる。
最初は仮で `any` にして、後で正しい型に直す使い方はOK。

### Q. interface と type の違いは？

```typescript
// interface（オブジェクトの型定義に向いている）
interface User {
  name: string;
}

// type（Union型や複雑な型定義に向いている）
type ID = string | number;
```

基本的にどちらを使っても大きな違いはない。迷ったら **interface** を使う。

### Q. コンパイル（変換作業）って何？

TypeScript はそのままブラウザで動かない。JavaScript に変換（コンパイル）が必要。

```bash
# TypeScript → JavaScript に変換
npx tsc

# ts-node を使うと変換→実行を一気にやってくれる
npx ts-node index.ts
```

---

## 参考リソース

| リソース | 説明 | 難易度 |
|---------|------|--------|
| TypeScript 公式ドキュメント（日本語） | 正確な情報はここ。辞書として使う | ★★★ |
| TypeScript Deep Dive（日本語版） | 体系的に学べる無料本 | ★★ |
| Cursor + AIチャット | わからないことをその場で聞ける | ★ |

---

## Cursor での学習フロー

```
1. このファイルを Cursor で開く
2. Ctrl+L でAIチャットを開く
3. 「フェーズ1の演習課題をやりたい。まず index.ts を作るところから教えて」
4. AIの指示に従って進める
5. エラーが出たら「このエラーはなぜ起きている？」とAIに聞く
6. 解決したらこのファイルのチェックリストにチェックを入れる
```
