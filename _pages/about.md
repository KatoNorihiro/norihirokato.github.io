---
layout: default
title: プロフィール
permalink: /
---

<link rel="stylesheet" href="{{ '/assets/css/research-site.css' | relative_url | bust_file_cache }}">

<article class="research-profile" markdown="1">
<header class="profile-intro" markdown="0">
  <img class="profile-portrait" src="{{ '/assets/img/prof_pic.jpg' | relative_url | bust_file_cache }}" width="200" height="200" alt="加藤徳啓の顔写真">
  <div class="profile-identity">
    <p class="profile-summary">研究経歴・業績概要</p>
    <h1>{{ site.title }}</h1>
    <p class="profile-reading">かとう のりひろ · Norihiro Kato</p>
  </div>
  <div class="profile-affiliation">
    <p>慶應義塾大学大学院 理工学研究科 人間・社会システム情報科学専攻 在学中</p>
    <p>連絡先　<a href="mailto:{{ site.data.socials.email }}">{{ site.data.socials.email }}</a></p>
  </div>
</header>

## 研究分野・研究テーマ

専門分野は音声・音楽情報処理です。

- 隠れマルコフモデルを用いたピアノ練習演奏の分析と学習評価
- リアルタイムMRI（rtMRI）動画像を用いた音声合成および発話文字推定
- 音声言語基盤モデルを用いた音声好感度推定

## 研究経験

音声・音楽情報処理分野において、ピアノ演奏の録音データ分析、rtMRI動画像の前処理、機械学習モデルの比較・評価、音声言語基盤モデルを用いた音声好感度推定などに取り組んできた。研究成果について、査読付き国際会議論文の執筆および国内学会・研究会での口頭・ポスター発表の経験を有する。

{% include_relative _sections/career.md %}

<h2 id="awards">受賞歴</h2>

| 年月      | 賞名                                                 |
| --------- | ---------------------------------------------------- |
| 2022年9月 | 第21回情報科学技術フォーラム 学生奨励賞              |
| 2022年9月 | 第21回情報科学技術フォーラム FITヤングリサーチャー賞 |
| 2023年2月 | 釧路高専特別賞                                       |
| 2023年3月 | 情報処理学会第85回全国大会 学生奨励賞                |
| 2023年5月 | 国立高等専門学校機構 学生表彰                        |

[研究業績]({{ '/publications/' | relative_url }})

</article>
