# 3D AI Model Generator

3Dプリントに適した3Dモデルを生成するAIシステム

## 概要

テキスト入力から3Dプリント可能なSTLファイルを生成します。
パラメトリックモデリングを使用して、確実に3Dプリント可能な形状を生成します。

## 目標

- RC用タイヤホイールなどの機械部品を生成
- STL形式での出力
- 3Dプリント適合性の保証

## 技術スタック

- Python 3.8+
- CadQuery - パラメトリック3Dモデリング
- trimesh/numpy-stl - STL出力
- OpenAI API / ローカルLLM - テキスト解析

## プロジェクト構造

```
3DAI/
├── src/
│   ├── generators/      # 各種モデルジェネレータ
│   ├── parsers/         # テキスト解析
│   ├── exporters/       # STL等のエクスポート
│   └── main.py          # メインエントリポイント
├── models/              # 生成された3Dモデル
├── tests/
├── requirements.txt
└── README.md
```

## セットアップ

```bash
pip install -r requirements.txt
```

## 使用方法

```bash
python src/main.py "RC用のタイヤホイール"
```

## ライセンス

MIT
