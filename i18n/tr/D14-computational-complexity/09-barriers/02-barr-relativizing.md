---
title: Görelileşen ispatlar
source: content/D14-computational-complexity/09-barriers/02-barr-relativizing.md
source_hash: "29488fb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bir teoremin testi ne zaman geçtiğini kesin olarak söylüyor ve bunu Bölüm 1-7'nin teoremlerine uyguluyoruz.

## Kâhinli önermeler

::: definition def:barr-relativizing (Her kâhinle geçerlidir) {lean="none: Mathlib has no classes defined by time or space"}
$S$, makinelerle ya da devrelerle tanımlanan sınıflar hakkında bir önerme olsun. $A \subseteq \{0, 1\}^*$ için $S^A$, bütün sınıflarının bütün makinelerinin ve devrelerinin $A$ kâhinini aldığı önerme olsun. $S^A$ her $A$ için doğruysa $S$ önermesi *her kâhinle geçerlidir*. Ayrıntılar şöyledir.

1. Bir makine, @def:phie-relativized içindeki gibi, bir soru şeridi ve üç durum daha alır. Alanı sınırlıysa makinenin soru şeridinde uğradığı hücreler alana sayılır.
2. Bir devre $A$ için kapılar alır. Böyle bir kapının herhangi bir $m \geq 0$ sayıda girdi düğümü vardır ve değerlerinin kelimesi $A$ içindeyse $1$ verir. $m + 1$ kapı olarak sayılır.
3. Bir indirgeme ($\leq_p$ ya da $\leq_\ell$) kâhinsiz hesaplanır.
:::

Bütün makineleri ve devreleri aynı kâhini alırsa satır satır doğru kalan bir ispata [[relativizing-proof|**görelileştirilebilen ispat**]] (proof that relativizes) denir; böyle bir ispatın *görelileştiğini* de söyleriz. Bu ikinci kavram bir metin hakkındadır ve kesin değildir. Onu yalnızca bir yönde kullanırız: görelileşen bir ispatımız varsa teoremi her kâhinle geçerlidir.

::: proposition prop:barr-relativization (Görelileştirme engeli) {lean="none: Mathlib has no classes defined by time"}
Ne $\mathrm{P} = \mathrm{NP}$ ne de $\mathrm{P} \neq \mathrm{NP}$ her kâhinle geçerlidir. Demek ki görelileşen hiçbir ispat $\mathrm{P} = \mathrm{NP}$ olup olmadığına karar vermez.
:::

::: proof
Birinci önerme @thm:phie-baker-gill-solovay teoreminin $B$ kâhiniyle, ikincisi $\mathrm{TQBF}$ ile yanlıştır.
:::

Buna [[relativization-barrier|**görelileştirme engeli**]] (relativization barrier) denir. İki kâhin bir soruya iki farklı cevap veriyorsa sorunun bu engeli vardır. $\mathrm{P}$ ve $\mathrm{PSPACE}$ için aynı iki kâhin işe yarar. $\mathrm{NP}^B \subseteq \mathrm{PSPACE}^B$ olur. Ayrıca $\mathrm{PSPACE}^{\mathrm{TQBF}} = \mathrm{PSPACE}$ olur, çünkü soru şeridi alana sayılır, dolayısıyla soruların uzunluğu polinomdur ve bir makine cevapları kendisi hesaplayabilir. $\mathrm{NP}$ ve $\mathrm{coNP}$ için birinci kâhin yine $\mathrm{TQBF}$'dir, ikincisini @sec:barr-random-oracle verir.

::: example ex:barr-hierarchy (Zaman hiyerarşisi, satır satır)
@sec:tihi-hierarchy, @thm:tihi-time-hierarchy ispatının ihtiyaç duyduğu dört olguyu listeler. Bütün makinelerin $A$ kâhini olsun.

1. *Makinelerin listesi.* Bir kod artık soru şeridini ve onun üç durumunu da listeler. Kod hâlâ, yeterince büyük her uzunlukta olabilen sonlu bir kelimedir.
2. *Simülasyon.* $U$ evrensel makinesi, $M$'nin soru şeridini fazladan bir çalışma şeridi olarak tutar. $M$ sorduğunda $U$ soruyu kendi soru şeridine kopyalar ve $A$'ya sorar. $l$ uzunluğunda bir soru $M$'ye en az $l$ adıma mal olur, çünkü soru şeridi her sorudan sonra boştur. Demek ki $t$ adımlık bir çalışmanın sorularının toplam uzunluğu en çok $t$'dir ve kopyalamanın maliyeti $M$'nin $O(t)$ adım daha atmasınınki kadardır. $U$ için sınır sabit bir çarpanla değişir.
3. *Saat.* Kendi şeritlerinde çalışır ve hiçbir şey sormaz.
4. *Ters cevap.* Bu iki durumun yerini değiştirir ve $A$ ile hiçbir ilgisi yoktur.

Demek ki teorem her kâhinle geçerlidir. Soru şeridi bir sorudan sonra kelimesini korusaydı ikinci olgu başka bir ispat gerektirirdi: $M$ bir harfi değiştirip yeniden sorabilirdi.
:::

## Bölüm 1-7'nin teoremleri

Bir makineyi yalnızca adım adım çalıştıran ya da onu bir alt program olarak alan bir simülasyon, bir kâhinle doğru kalır. Tablo, ana teoremlerden bazılarını ele alır.

| Teorem | Her kâhinle | Neden |
| --- | --- | --- |
| zaman hiyerarşileri, @thm:tihi-time-hierarchy ve @thm:tihi-ntime-hierarchy | evet | makineler başka makineleri bir saatle çalıştırır |
| $\mathrm{P}$ ile tam kümeler arasındaki kümeler, @thm:npcr-ladner | evet | aynı neden, $\mathrm{SAT}$ yerine $\mathrm{NP}^A$'nın tam bir kümesiyle |
| Savitch ve Immerman-Szelepcsényi, @thm:spcx-savitch ve @thm:spcx-immerman-szelepcsenyi | evet | bir konfigürasyon soru şeridini içerir, dolayısıyla bir soru bir adımı denetler |
| $\Sigma_k^p = \Pi_k^p$ ise hiyerarşi çöker, @thm:phie-collapse | evet | niceleyiciler birleştirilir; makine bir alt programdır |
| $\mathrm{BPP} \subseteq \Sigma_2^p \cap \Pi_2^p$, @thm:bppr-sigma-two | evet | makine bir alt programdır |
| $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{\#P}}$, @thm:shrp-toda | evet | sertifikalar birleştirilir ve sayılır |
| $\mathrm{NP}$'nin her kümesi $\mathrm{SAT}$'a indirgenebilir, @thm:ckl-cook-levin ve @thm:npcr-short-cook-levin | hayır | @prop:barr-fails, Madde 1 |
| $\mathrm{PSPACE}$'in her kümesi $\mathrm{TQBF}$'ye indirgenebilir, @thm:spcx-tqbf | hayır | @prop:barr-fails, Madde 1 |
| $\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(\sqrt{T \log T})$, @thm:spcx-williams | hayır | @prop:barr-fails, Madde 2 |
| parite $\mathrm{AC}^0$ içinde değildir, @thm:ckts-parity | hayır | $A$ parite ise $A$ için bir kapı yeterlidir |

::: proposition prop:barr-fails (Bir simülasyondan fazlasını isteyen üç teorem) {lean="none: Mathlib has no classes defined by time or space"}
1. Ne $A \leq_p \mathrm{SAT}$ ne de $A \leq_p \mathrm{TQBF}$ olan bir $A \in \mathrm{P}^A$ kümesi vardır.
2. $T(n) = n^2 + 2$ olsun. $\mathrm{DTIME}^A(T) \not\subseteq \mathrm{SPACE}^A(\sqrt{T \log T})$ olan karar verilebilir bir $A$ kümesi vardır.
:::

::: proof
*Madde 1.* $A$ karar verilemez olsun. Bir makine girdisini soru şeridine kopyalar ve sorar, dolayısıyla $A \in \mathrm{P}^A$ olur. Karar verilebilir bir kümeye indirgenebilen bir küme karar verilebilirdir, dolayısıyla $A$ ne $\mathrm{SAT}$'a ne de $\mathrm{TQBF}$'ye indirgenebilir.

*Madde 2.* Fikir, bir makinenin kendi alanından daha uzun bir soru soramamasıdır. $L_A = \{ 1^n : 1^{n^2} \in A \}$ olsun. Bir makine $1^n$ üzerinde $O(T)$ zamanda $1^{n^2}$ yazar ve sorar. Demek ki $L_A \in \mathrm{DTIME}^A(T)$ olur. $s(n) = \sqrt{T(n) \log T(n)}$ olsun. Bu, $n^2$'den daha yavaş büyür.

$M_1, M_2, \dots$, bir kâhinli makine ile bir $c_i$ sabitinden oluşan bütün ikililerin bir listesi olsun. $i$ aşamasında $c_i \, s(n_i) < n_i^2$ olan en küçük $n_i > n_{i-1}$ sayısını alın; burada $n_0 = 0$'dır. $M_i$'yi $1^{n_i}$ üzerinde o andaki $A$ kümesiyle, en çok $c_i \, s(n_i)$ hücre kullandığı sürece çalıştırın ve bir konfigürasyon iki kez ortaya çıkarsa durun. Kabul etmezse $1^{n_i^2}$ kelimesini $A$'ya koyun. Çalışma, $1^{n_i^2}$ kadar uzun hiçbir kelime sormaz ve sonraki aşamaların bütün kelimeleri daha uzundur. Demek ki cevapları son $A$ için de doğru kalır ve $M_i$ bu alan içinde $L_A$'ya karar vermez. Her aşama sonlu bir hesaplamadır ve $n_i$'ler büyür. Demek ki $A$ karar verilebilirdir.
:::

Makineler hakkındaki, “hayır” yazan üç satırda ispat bir adımın içine bakar. Cook ve Levin teoremi bir çalışmayı bir formül olarak yazar ve bir adım sınırlı sayıda harfe dokunur. $A$'ya sorulan bir soru, bir adımda bütün soru şeridine dokunur ve sınırlı sayıda harften oluşan hiçbir küme cevabın doğru olup olmadığını göstermez. Geçersiz kalan satır budur. $\mathrm{TQBF}$ için ve @thm:spcx-williams için de aynı satırdır.

“Hayır” yazan bir teorem daha zayıf değildir. $\mathrm{P} \neq \mathrm{NP}$ için bir ispatın en az bir kez ihtiyaç duyduğu türden bir teoremdir. Bölüm 10'daki Shamir teoremi bunların bir başkasıdır.

İki teorem bir açıklama gerektirir. @thm:spcx-cook-mertz, ağacı hesaplayan $F$ makinesi bir kâhine soru sorarsa da doğru kalır, çünkü ispatı $F$'yi yalnızca bir alt program olarak kullanır. @thm:ckts-barrington devreleri programlara dönüştürür ve $A$ için kapılarla önce soru soran bir programın tanımı gerekirdi.

::: pitfall pit:barr-fixed-set (İfadenin biçimi önemlidir)
“$\mathrm{SAT}$ NP-tamdır” önermesi bazı kâhinlerle yanlıştır, çünkü $\mathrm{SAT}$ sabit bir kümedir. “$\mathrm{NP}$'nin tam bir kümesi vardır” önermesi her kâhinle geçerlidir. $\mathrm{NP}^A$'nın tam bir kümesinin elemanları üçlülerdir: bir makinenin kodu, bir $x$ girdisi ve bir $1^t$ kelimesi. $A$ kâhinli makine $x$'i en çok $t$ adımlık bir yolda kabul etmelidir.
:::

::: check chk:barr-relativizing
1. @prop:barr-fails, Madde 1'deki $A$ kümesi boş olabilir mi? Karar verilebilir olabilir mi?
2. Savitch teoreminin satırında soru şeridi neden alana sayılmalıdır? Aksi hâlde $O(\log n)$ çalışma hücresi olan bir makine ne yapabilirdi?
3. “$\mathrm{NP} \subseteq \mathrm{EXP}$” her kâhinle geçerli midir?
:::
