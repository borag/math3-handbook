---
title: Özet
source: content/F3-set-theory/01-paradoxes-axioms/summary.md
source_hash: "e3bd68d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Naif kavrama, yani “her özellik bir küme tanımlar” görüşü yanlıştır. Russell kümesi $\{x : x \notin x\}$ bir çelişki verir ve Cantor'un bütün kümelerin kümesi paradoksu aynı argümandır. Aksiyomlar $\{x \in A : \varphi(x)\}$ kümesine yalnızca var olan bir $A$ kümesinin içinde izin verir.
- Küme teorisinin dilinde yalnızca $\in$ ve $=$ vardır (@def:zfc-formula). Bir serbest değişkenli formül bir sınıftır (@def:zfc-class). Aynı elemanlara sahip bir küme bulunmayan sınıfa öz sınıf denir. $\mathbf{V}$ ve Russell sınıfı böyledir.
- Genişleme aksiyomu ve ayırma aksiyom şeması, tek olan boş kümeyi (@prop:zfc-empty-unique), $A \cap B$ ve $A \setminus B$ kümelerini ve boş olmayan $\mathcal{F}$ için $\bigcap \mathcal{F}$ kümesini verir (@prop:zfc-intersection-set). Bütün kümeleri içeren bir küme yoktur (@thm:zfc-no-universal-set).
- Çiftleme aksiyomu, birleşim aksiyomu ve kuvvet kümesi aksiyomu $\{a, b\}$, $\bigcup A$, $A \cup B$ ve $\mathcal{P}(A)$ kümelerini verir. Sonsuzluk aksiyomu bir tümevarımsal küme verir (@def:zfc-inductive), dolayısıyla $\omega$ kümesini de verir.
- Değiştirme aksiyom şeması, bir kümenin bir sınıf fonksiyonu altındaki görüntüsünün bir küme olduğunu söyler (@def:zfc-replacement). $\emptyset$ ile birlikte ayırma aksiyom şemasını, kuvvet kümesi ile birlikte çiftleme aksiyomunu ispatlar (@prop:zfc-replacement-separation, @prop:zfc-pairing-from-replacement).
- Temel aksiyomu, boş olmayan her kümenin bir $\in$-minimal elemanı olduğunu söyler (@def:zfc-foundation). Bu yüzden hiçbir küme kendisinin elemanı değildir ve $a \in b \in a$ biçiminde döngüler yoktur (@thm:zfc-no-self-member). Seçim aksiyomu, boş olmayan kümelerden oluşan her küme için bir seçim fonksiyonu verir (@def:zfc-choice). ZF ve ZFC, @def:zfc-zfc içindeki listelerdir.
- Kalıtsal sonlu kümeler, $H_0 = \emptyset$, $H_{n+1} = \mathcal{P}(H_n)$ aşamalarındaki kümelerdir (@def:zfc-hereditarily-finite). $d(n) = \{d(i) : n \text{'nin } i \text{. biti } 1\}$ ile tanımlanan Ackermann dönüşümü $d$, $\mathbb{N}$ kümesinden $\mathrm{HF}$ sınıfı üzerine bir bire bir örten dönüşümdür (@thm:zfc-ackermann). @alg:zfc-ackermann ve @alg:zfc-hf-ops kodlarla hesap yapar. Sonsuzluk aksiyomu dışındaki her aksiyom $\mathrm{HF}$ içinde geçerlidir (@thm:zfc-hf-model).
- Mathlib içinde `ZFSet` tipi aksiyomları teorem olarak sağlar: `ZFSet.ext`, `ZFSet.mem_pair`, `ZFSet.mem_sUnion`, `ZFSet.mem_powerset`, `ZFSet.mem_sep`, `ZFSet.omega_succ` ve `ZFSet.regularity`.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{V}$ | bütün kümelerin sınıfı | @sec:zfc-language |
| $\{x \in A : \varphi(x)\}$ | $A$ kümesinin $\varphi$ formülünü sağlayan elemanlarının kümesi | @sec:zfc-separation |
| $\bigcap \mathcal{F}$ | boş olmayan bir kümeler kümesinin kesişimi | @sec:zfc-separation |
| $\bigcup A$ | $A$ kümesinin elemanlarının birleşimi | @sec:zfc-pairing-union |
| $\mathcal{P}(A)$ | $A$ kümesinin kuvvet kümesi | @sec:zfc-pairing-union |
| $S(x)$ | ardıl, yani $x \cup \{x\}$ | @sec:zfc-infinity-replacement |
| $\omega$ | en küçük tümevarımsal küme | @sec:zfc-infinity-replacement |
| $F[A]$ | $A$ kümesinin $F$ sınıf fonksiyonu altındaki görüntüsü | @sec:zfc-infinity-replacement |
| $H_n$ | kalıtsal sonlu kümelerin $n$. aşaması | @sec:zfc-hereditarily-finite |
| $\mathrm{HF}$ | kalıtsal sonlu kümelerin sınıfı | @sec:zfc-hereditarily-finite |
| $d(n)$ | Ackermann kodu $n$ olan küme | @sec:zfc-hereditarily-finite |
| $c(x)$ | kalıtsal sonlu bir kümenin Ackermann kodu | @sec:zfc-hereditarily-finite |
