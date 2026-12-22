---
title: "Notlar"
source: content/P4-stochastic-processes/06-chains-queues/notes.md
source_hash: "fd482535"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

A. K. Erlang, 1909'da bir telefon santralindeki çağrılar üzerine yazdı [@erlang1909]. Andrey Kolmogorov, 1931'de sürekli zamanlı Markov süreçlerini kurdu ve onlar için ileri ve geri denklemi türetti [@kolmogorov1931b]. Sonradan William Feller olan Willy Feller, 1940'ta yalnızca sıçramalarla hareket eden süreçleri ele aldı [@feller1940]. Minimal çözüme çoğu zaman onun adı verilir.

David Kendall, 1953'te kuyrukları gömülü Markov zincirleriyle inceledi [@kendall1953]. M/M/c gibi adlara Kendall gösterimi denir. Paul Burke, 1956'da, dengedeki, hizmetleri üstel olan bir kuyruğun, her sunucu sayısı için, aldığı akışla aynı türden bir akış gönderdiğini ispatladı [@burke1956]. James Jackson'ın bekleme sıralarının ağları üzerine makalesi bunu 1957'de izledi [@jackson1957].

## Buradan nereye

Yenileme teorisi üzerine olan sonraki bölüm, olaylar arasında üstel olmayan boşluklara izin verir. $P_t(x, y)$'nin yakınsamasına, tek bir duruma dönüş zamanları üzerinden ikinci bir yol verir. Dallanma süreçleri üzerine olan bölüm, kuşaklar hâlinde büyüyen ve çocuk sayıları genel olan nüfuslar için @prop:ctq-yule önermesindekine benzer bir limiti ispatlar.

## Başka kitaplar

James Norris (1997), sürekli zamanlı zincirleri Bölüm 2 ve 3'te ele alır; uygulamaların arasında kuyruklar ve ağlar vardır [@norris1997].

## Lean

Mathlib'de bir matrisin üsteli `NormedSpace.exp` olarak, değişmeli matrisler için ise, @exr:ctq-lean-semigroup alıştırmasının kullandığı `Matrix.exp_add_of_commute` vardır. Mathlib'de Q-matrisleri, minimal zincirler ya da kuyruklar bilmiyoruz [@mathlib2026].
