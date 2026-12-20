---
title: Özet
source: content/D11-olympiad-combinatorics/01-attack/summary.md
source_hash: "14d276fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir problemi yavaş okuyun ve verilenin ne olduğunu, neyin istendiğini ve cevabın hangi biçimde olduğunu yazın. El sıkışma bulmacası (@prop:atk-handshake) bu okumaya boyun eğer: cevaplar üzerindeki sınır $0, 1, \dots, 2n$ listesini zorunlu kılar, uçtaki cevaplar bir çift oluşturur ve bir tümevarım bu çifti ortadan kaldırır.
- Küçük durumları hesaplayın, bir tabloya koyun ve her gözlemi yazın. Josephus çemberinin tablosu $J(2^m + l) = 2l + 1$ tahminini verir.
- Bir tablo ispat değildir. $n$ nokta arasındaki kirişlerin bir çemberi böldüğü bölgelerin sayısı $1, 2, 4, 8, 16$ ile başlar ve $32$ ile değil, $31$ ile devam eder. Cevabın $n$'nin bir fonksiyonu olması için bile “hiçbir üç kiriş aynı noktadan geçmez” gibi bir koşul gerekebilir.
- Problemin yapısında bulunan bir indirgeme bağıntısı, bir tahmini ispata dönüştürür. Josephus çemberinde bir tur, çemberi yarıya indirir (@lem:atk-josephus-rec, @prop:atk-josephus). IMO 2011 terazi probleminde teraziye konan en ağır ağırlık belirleyicidir (@lem:atk-heaviest) ve en hafif ağırlık $2n - 1$ yolla eklenebilir, böylece $f(n) = 1 \cdot 3 \cdots (2n - 1)$ olur (@prop:atk-balance).
- Problemi değiştirin. 100'e kadar oyunda olduğu gibi sondan başa doğru çalışın. Art arda iki 1 içeren dizgilerde olduğu gibi tümleyeni sayın. Ardışık tam sayıların çarpımlarında olduğu gibi bir sayıma çevirin (@prop:atk-consecutive-product). Bir koşulun ne yaptığını görmek için koşulu ekleyin ya da çıkarın.
- Daha genel bir önerme, ispatlaması daha kolay olabilir. $1 + \frac14 + \dots + \frac{1}{n^2} \le 2 - \frac{1}{n}$ sınırı tümevarımla geçer, 2 sınırı geçmez (@prop:atk-inverse-squares). $c$ kesişimi olan ve hiçbir üçü aynı noktadan geçmeyen herhangi $m$ kiriş, daireyi $1 + m + c$ bölgeye ayırır (@lem:atk-chords) ve böylece bir çember üzerindeki $n$ nokta $1 + \binom{n}{2} + \binom{n}{4}$ bölge verir (@prop:atk-circle-regions).
- Yazılı bir çözüm önce cevabı belirtir, cevabın işe yaradığını ispatlar ve başka hiçbir şeyin işe yaramadığını ispatlar (@prop:atk-equal-split). Her adımın gerekçesi sayfada yer alır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J(n)$ | $n$ kişilik Josephus çemberinde hayatta kalan | @sec:atk-small-cases |
| $R(n)$ | bir dairenin, çemberi üzerindeki genel konumlu $n$ nokta arasındaki kirişlerle bölündüğü bölgelerin sayısı | @sec:atk-small-cases |
