---
title: Özet
source: content/D11-olympiad-combinatorics/12-games/summary.md
source_hash: "662ce2da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Normal oyun kuralıyla oynanan sonlu bir tarafsız oyunda, bir stratejisi olan bir kazanan vardır. P-konumları, son hamleyi yapan oyuncunun kazandığı konumlardır. Bunlar, hiçbir hamlesi küme içinde kalmayan ve her diğer konumdan kümeye giden bir hamlenin bulunduğu kümeyi oluşturur (@thm:cgt-zermelo). Bir çıkarma oyunu, yığınları sırayla etiketleyerek çözülür. Putnam 2006 yığın oyununda ise bir bileşik sayı dizisi sayesinde sonsuz sayıda P-konumu vardır (@prop:cgt-prime-heap).
- Bir eşleştirme stratejisi her hamleye eşiyle karşılık verir, böylece iyi konumlardan oluşan bir sınıfı korur. Yuvarlak masadaki madenî paraları (@prop:cgt-round-table) ve Putnam 2020 çivilerini (@prop:cgt-pegs) kazandırır. Aynı anda iki tehdit oluşturan bir hamle, Putnam 2002 çokyüzlü oyununu kazandırır (@prop:cgt-polyhedron).
- Strateji çalma, fazladan bir hamlenin hiçbir zaman zarar vermediği durumlarda ikinci oyuncunun kazanma stratejisinin olamayacağını gösterir. Birinci oyuncu Chomp oyununu (@thm:cgt-chomp) ve Hex oyununu (@prop:cgt-hex-first) kazanır, ayrıca hiçbir tahtada XOX oyununu kaybetmez (@prop:cgt-tic-tac-toe). Bunların hepsi, bilinen bir strateji olmadan gösterilir.
- Bir Nim konumu ancak ve ancak yığınların Nim toplamı 0 ise bir P-konumudur. Kazandıran hamle, bir $a_i$ yığınını $a_i \oplus s$ değerine indirir (@thm:cgt-bouton).
- Bir konumun Grundy değeri, seçeneklerinin değerlerinin mex değeridir ve ancak ve ancak konum bir P-konumu ise 0'dır (@lem:cgt-grundy-zero). Oyunların toplamının değeri, parçaların değerlerinin Nim toplamıdır (@thm:cgt-sprague-grundy). Böylece sonlu bir tarafsız oyunun her konumu, toplamlarda tek bir Nim yığını gibi davranır.
- Bir çıkarma oyununun değerleri bir noktadan sonra periyodiktir (@lem:cgt-subtraction-period). Kayles oyununun değerleri 71'den itibaren 12 periyotludur. Wythoff oyununun P-konumları $(\lfloor k \phi \rfloor, \lfloor k \phi^2 \rfloor)$ ikilileri ve bunların ayna görüntüleridir (@prop:cgt-wythoff).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a \oplus b$ | $a$ ile $b$'nin Nim toplamı: ikilik tabandaki basamaklarının elde olmadan toplanması | @sec:cgt-nim |
| $\operatorname{mex} S$ | $S$ sonlu kümesinde bulunmayan en küçük doğal sayı | @sec:cgt-sprague-grundy |
| $\mathcal{G}(x)$ | $x$ konumunun Grundy değeri | @sec:cgt-sprague-grundy |
| $\phi$ | altın oran $(1 + \sqrt{5})/2$ | @sec:cgt-computing |
