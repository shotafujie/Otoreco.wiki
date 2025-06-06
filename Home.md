# Otoreco - リアルタイム文字起こし自動修正アプリ

## 📖 概要

**Otoreco（オトレコ）** は、Web Speech APIを使用したリアルタイム文字起こしアプリです．認識結果を一度修正すると，同じ単語が以降自動で修正される便利な機能を持っています．

### 🎯 解決する課題
- リアルタイム文字起こしでの誤認識
- 同じ単語を何度も手動修正する手間
- 効率的な音声入力環境の構築

## ✨ 主要機能

### 🔧 自動置換機能
一度修正した文字列は，以降自動的に正しい文字列に置換されます．

### 🎤 リアルタイム認識
Web Speech APIによる即座の音声認識（日本語対応）

### 🎨 シンプルな操作
1. 誤認識された文字列を選択
2. 「修正を適用」ボタンをクリック  
3. 正しい文字列を入力
4. 以降は自動修正！

## 📸 スクリーンショット

### メイン画面
![メイン画面](images/main-screen.png)
*リアルタイム文字起こしの様子*

### 修正機能
![修正機能](images/correction-feature.png)
*文字列選択から修正適用まで*

### 置換履歴
![置換履歴](images/replacement-history.png)
*修正済み文字列の一覧表示*

## 🛠 技術スタック

- **音声認識**: Web Speech API
- **フロントエンド**: HTML/CSS/JavaScript
- **開発支援**: Perplexity AI

## 📚 ドキュメント

- [[⚙️ 技術仕様](https://github.com/shotafujie/Otoreco/wiki/%E2%9A%99%E6%8A%80%E8%A1%93%E4%BB%95%E6%A7%98)](技術仕様) - API仕様と実装詳細
- [[📝 開発メモ](https://claude.ai/chat/%E9%96%8B%E7%99%BA%E3%83%A1%E3%83%A2)](開発メモ) - 開発プロセスと工夫点
- [[🔮 今後の改善案](https://claude.ai/chat/%E4%BB%8A%E5%BE%8C%E3%81%AE%E6%94%B9%E5%96%84%E6%A1%88)](今後の改善案) - 機能拡張のアイデア

## 🎯 特徴的なアプローチ

このプロジェクトでは，**Perplexity AIとの協働開発**を試みています．できる限り文字入力・音声入力での指示でコードを生成し，手作業でのコード修正を最小限に抑える実験的な開発手法を採用しました．

## 📝 クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/your-username/otoreco.git

# ファイルを開く
cd otoreco
open index.html  # ブラウザで開く
```

> **注意**: Web Speech APIはHTTPS環境で動作します．ローカル開発時は`localhost`または`file://`プロトコルをご使用ください．

---

**🔗 関連リンク**
- [[GitHubリポジトリ](https://github.com/your-username/otoreco)](https://github.com/shotafujie/otoreco)
- [[Issues](https://github.com/your-username/otoreco/issues)](https://github.com/shotafujie/otoreco/issues) - バグ報告・機能要望
- [[Discussions](https://github.com/your-username/otoreco/discussions)](https://github.com/shotafujie/otoreco/discussions) - 質問・アイデア交換

> **この文章はClaude Sonnet4によって生成されたものです．製作者`@fujiengineer`によるチェック済みです．**