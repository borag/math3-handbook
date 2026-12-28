---
title: Küçük derinlik için bilinenler
source: content/D14-computational-complexity/06-circuits/09-ckts-small-depth.md
source_hash: "85e50975"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitap, $\mathrm{SAT}$'ın devreleri için bir sabit çarpı $n$'den daha büyük hiçbir alt sınır ispatlamaz. Daha zayıf devreler için güçlü alt sınırlar vardır. Bu kısım bunlardan ikisini ifade eder. Devreler ve ispatlar üzerine olan cilt (D24) onları ispatlar; Boole fonksiyonları üzerine olan ciltte (D9) ise Fourier analizinden araçlar vardır.

## Parite sabit derinlikten fazlasını ister

Bu kısımda $\mathrm{AC}^0$ ve $\mathrm{NC}^1$ aynı zamanda düzgünlük koşulu olmayan sınıfları da gösterir. Böylece alt sınırlar her devre ailesi için geçerlidir.

Önce girdilerin ve girdi değillemelerinin tümel evetlemelerinin bir tikel evetlemesini ele alın. $x_i$'yi içermeyen bir tümel evetleme $x_i$ değiştiğinde değerini korur, ama parite değişir. Demek ki en az bir kez doğru olan her tümel evetleme $n$ değişkenin hepsini içerir ve yalnızca bir $x$ için doğrudur. Bu yüzden $n \geq 1$ bitin paritesi $2^{n-1}$ tümel evetleme ister. Daha çok katman çok şey kazandırır, ama yeterince değil.

::: theorem thm:ckts-parity (Parite AC⁰ içinde değildir) {lean="none: stated only; Mathlib has no Boolean circuits"}
$d \geq 2$ olsun ve $\neg$ kapılarına ve herhangi sayıda düğümü olan $\wedge$ ve $\vee$ kapılarına izin verilsin. Öyle bir $\varepsilon > 0$ sabiti vardır ki bütün büyük $n$'ler için, $n$ bitin paritesini hesaplayan ve derinliği $d$ olan her devrenin $2^{\varepsilon n^{1/(d-1)}}$'den fazla kapısı vardır. Demek ki parite $\mathrm{AC}^0$ içinde değildir.
:::

Polinom büyüklüğün mümkün olmadığını M. Ajtai ile M. Furst, J. Saxe ve M. Sipser gösterdi [@ajtai1983; @furstsaxesipser1984]. Teoremdeki sınır J. Håstad'ındır [@hastad1986]. Fikir, girdilerin çoğunu rastgele sabitlemektir. O zaman yüksek olasılıkla en alttaki iki katman öyle basitleşir ki $\wedge$ ile $\vee$'nin yerleri değiştirilebilir ve iki katman birleştirilebilir. $d - 2$ turdan sonra devreden neredeyse hiçbir şey kalmaz, ama kalan girdilerin paritesi hâlâ bir paritedir.

Parite $\mathrm{NC}^1$ içinde olduğundan $\mathrm{AC}^0 \neq \mathrm{NC}^1$ olur. Derinlik $3$ için teoremin sınırı $2^{\varepsilon \sqrt n}$'dir. 23 Eylül 2026 tarihli ve 25 Aralık 2026'da hakem incelemesinden geçmemiş bir ön baskıda OpenAI, $\mathrm{P}$ içinde, alt sınırı daha büyük olan bir küme bulunduğunu iddia ediyor [@openai2026ao]. Bu küme için, tikel evetlemelerin tümel evetlemelerinin bir tikel evetlemesinin, her $c$ sabiti ve bütün büyük $n$'ler için $2^{c \sqrt n}$'den fazla kapı gerektirdiği söyleniyor.

## Değillemesiz devreler

Bir girdinin $0$'dan $1$'e değişmesi bir fonksiyonun değerini hiçbir zaman $1$'den $0$'a değiştirmiyorsa fonksiyon *monotondur*. Kapıları yalnızca $\wedge$ ve $\vee$ olan devreler tam olarak monoton fonksiyonları hesaplar. “Bu çizgede $k$ köşeli bir klik var mı” sorusu ayrıtlara göre monotondur.

::: theorem thm:ckts-clique (Razborov) {lean="none: stated only; Mathlib has no Boolean circuits"}
Şu özelliği taşıyan $k(n)$ sayıları ve bir $c > 0$ sabiti vardır. $n$ büyük olsun ve yalnızca $\wedge$ ve $\vee$ kapıları olan bir devre, $n$ köşeli bir çizgenin $k(n)$ köşeli bir kliği olup olmadığına karar versin. O zaman devrenin $n^{c \log n}$'den fazla kapısı vardır.
:::

A. A. Razborov bunu 1985'te ispatladı [@razborov1985]. Aynısı değillemeli devreler için doğru olsaydı $\mathrm{P} \neq \mathrm{NP}$ çıkardı. Ama değillemeler yardımcı olur. Razborov'un yöntemi, iki parçalı çizgelerde mükemmel eşlemeler için de her polinomdan büyük bir alt sınır verir ve bu problemin polinom zamanlı bir algoritması vardır [@razborov1985a]. Demek ki teorem bütün devrelere taşınamaz.

## Resmin bütünü

@fig:ckts-classes bu bölümün sınıflarını gösterir:
$$ \mathrm{AC}^0 \subseteq \mathrm{NC}^1 \subseteq \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{AC}^1 \subseteq \mathrm{NC}^2 \subseteq \mathrm{NC} \subseteq \mathrm{P} \subseteq \mathrm{BPP} \subseteq \mathrm{P/poly} . $$ {#eq:ckts-chain}
Burada sonuncusu dışındaki bütün sınıflar düzgün olanlardır. Birinci kapsama @thm:ckts-parity gereğince kesin kapsamadır. Sonuncusu, $\mathrm{P/poly}$ içindeki karar verilemez kümeler nedeniyle kesin kapsamadır (@prop:ckts-tally). Bu kitap, $\mathrm{NC}^1$'den $\mathrm{BPP}$'ye kadarki kapsamaların hiçbiri için kesin kapsama olup olmadığına karar vermez.

::: figure fig:ckts-classes {fig=d14-ckts-classes width=0.95}
@eq:ckts-chain zinciri. İki $\neq$ işareti, @thm:ckts-parity ve @prop:ckts-tally gereğince kesin kapsama olanları gösterir.
:::

::: check chk:ckts-small-depth
1. $3$ bitin paritesi için, girdilerin değillemeleri bedava olmak üzere, derinliği $2$ olan bir devre verin. Kaç tümel evetlemesi vardır?
2. Kapıları yalnızca $\wedge$ ve $\vee$ olan bir devrenin monoton bir fonksiyon hesapladığını gösterin.
3. $\mathrm{CVP} \notin \mathrm{NC}$ olsaydı @eq:ckts-chain içindeki hangi kapsama kesin kapsama olurdu?
:::
