---
title: Neyin çözülmemiş olduğu ve neyin iddia edildiği
source: content/D7-extremal-combinatorics/11-graph-limits/08-glim-status.md
source_hash: "06e13487"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Zorlayıcı çizgeler

4-döngü için @eq:glim-four-cycle eşitsizliğinden daha fazlası doğrudur. Eşitlik yalnızca sabitler için geçerlidir (@exr:glim-c4-equality) ve iki sayının bir çizge dizisinin kuazi rastgele olup olmadığını belirlemesinin nedeni budur.

::: definition def:glim-forcing (Zorlayıcı çizge)
$H$ bir çizge olsun. $t(H, W) = t(K_2, W)^{e(H)}$ koşulunu sağlayan her $W$ grafonu hemen her yerde sabitse, $H$ çizgesine **zorlayıcı çizge** (forcing graph) denir.
:::

Çizgeler için denk bir biçim vardır. $G_n$, köşe sayıları sonsuza giden çizgeler olsun ve $t(K_2, G_n) \to p$ ile $t(H, G_n) \to p^{e(H)}$ sağlansın. @prop:glim-quasirandom ispatındaki gibi kompaktlıktan ve @thm:glim-sampling gereğince, $H$ ancak ve ancak her $p \in [0, 1]$ için böyle her dizi $p$ yoğunluğuyla kuazi rastgele ise bir zorlayıcı çizgedir.

::: proposition prop:glim-forcing (Zorlayıcı çizgeler özeldir)
$H$ bir zorlayıcı çizge olsun. O hâlde $H$ Sidorenko özelliğini taşır, iki parçalıdır ve bir döngü içerir.
:::

::: proof
$H$ bir orman ise, $K_2$'nin $W$ grafonu için $t(H, W) = t(K_2, W)^{e(H)}$ olur, çünkü bu grafonun bütün dereceleri $\frac{1}{2}$'dir (@sec:glim-sidorenko kısmının ikinci sorusuna bakın). Bu grafon sabit değildir. Demek ki $H$ bir döngü içerir ve özellikle derecesi en az 2 olan bir köşe içerir.

$H$'nin Sidorenko özelliğini taşımadığını varsayalım. O zaman $p = t(K_2, W_0)$ için $t(H, W_0) < p^{e(H)}$ olan bir $W_0$ grafonu vardır ve $0 < p < 1$ olur. $a = \sqrt{p}$ olsun ve $W_1$, $[0, a]^2$ üzerinde 1, başka yerlerde 0 olsun. Ayrıt yoğunluğu $p$'dir. $r$, $H$'nin yalıtılmış olmayan köşelerinin sayısı olsun. O zaman $r < 2 e(H)$ ve $t(H, W_1) = a^r > a^{2 e(H)} = p^{e(H)}$ olur. $0 \le s \le 1$ olmak üzere bütün $(1 - s) W_0 + s W_1$ grafonlarının ayrıt yoğunluğu $p$'dir ve $H$'nin yoğunluğu $s$'ye göre bir polinomdur. Demek ki $0 < s < 1$ olan en az bir $s$ için bu yoğunluk $p^{e(H)}$ olur. $H$ bir zorlayıcı çizge olduğundan, hemen her yerde $(1 - s) W_0 + s W_1 = p$ olur. Demek ki $[0, a]^2$ karesinde hemen her yerde $W_0 < p$, dışında hemen her yerde $W_0 > p$ olur. $[0, a]^2$ yerine $[1 - a, 1]^2$ ile aynı akıl yürütme, bu karede $W_0 < p$ ve dışında $W_0 > p$ verir. $0 < a < 1$ olduğundan iki kare, alanı pozitif olan bir küme kadar farklıdır. Bu bir çelişkidir. Demek ki $H$ Sidorenko özelliğini taşır ve @exr:glim-bipartite gereğince iki parçalıdır.
:::

J. Skokan ile L. Thoma'nın *zorlama sanısı* karşıtını söyler: döngüsü olan her iki parçalı çizge bir zorlayıcı çizgedir. Önerme ve ormanlar için @prop:glim-sidorenko-basic gereğince, bu sanı Sidorenko sanısını gerektirirdi.

## Bilinenler

Her iki önerme de sanıdır. Bu bölümde ispatı verilen durumlara ek olarak literatürde şu sonuçlar vardır.

- H. Hatami, Sidorenko özelliğini hiperküpler için ve yoğunlukları bir norm tanımlayan başka çizgeler için ispatladı [@hatami2010]. @exr:glim-cube en küçük yeni durumdur.
- D. Conlon, J. Fox ve B. Sudakov @thm:glim-cfs sonucunu ispatladı ve sanının bütün iki parçalı çizgeler için yaklaşık bir biçimini elde etti. İki parçalı çizgelerin geniş bir sınıfı için zorlayıcılık özelliğini de ispatladılar [@conlonfoxsudakov2010].
- D. Conlon, J. H. Kim, C. Lee ve J. Lee özelliği, belirli ağaç ayrışımları olan çizgeler için, belirli çizgelerin altbölüntüleri için ve bir çift döngünün bu özelliği taşıyan bir çizgeyle çarpımı için ispatladı [@conlonkim2018].
- D. Conlon ve J. Lee özelliği, bir taraftaki her dereceden köşelerin sayılarının bir bölünebilme koşulunu sağladığı iki parçalı çizgeler için ispatladı. Demek ki her iki parçalı çizgenin, bir tarafının şişirilmesiyle elde edilen ve bu özelliği taşıyan bir şişirilmesi vardır [@conlonlee2021].

OpenAI'nin 23 Eylül 2026 tarihli bir ön baskısı, Sidorenko sanısının yanlış olduğunu iddia ediyor [@openai2026i]. Ön baskı 35 köşeli ve 66 ayrıtlı, bağlantılı, iki parçalı bir çizge veriyor ve bu çizgenin en az bir sonlu çizgedeki yoğunluğunun @eq:glim-sidorenko sınırından küçük olduğunu iddia ediyor. Bu çizgenin zorlama sanısını çürüttüğünü de iddia ediyor. Ön baskı hakem denetiminden geçmemiştir. Yazarları ayrıca birinci önerme için Lean'de biçimsel bir ispat iddia ediyor, ama ikincisi için etmiyor. Aralık 2026'da hakem denetiminden geçmiş bir ispat ya da çürütme bilmiyoruz. Bu yüzden bu kitap her iki önermeyi de sanı olarak ele alır ve buradaki hiçbir akıl yürütme bu iddiayı kullanmaz.

## İki indisli değiştirilebilir diziler

Grafonların olasılık teorisinde ikinci bir kökeni vardır. Sonsuz bir W-rastgele çizgede (@def:glim-random-graph) komşuluk matrisinin $X_{ij}$ elemanları, köşeleri yeniden adlandırdığımızda ortak dağılımı değişmeyen rastgele değişkenlerdir. D. Aldous, dağılımı satırların ve sütunların permütasyonları altında değişmeyen iki indisli rastgele dizileri inceledi. Böyle her dizinin, bir $F$ fonksiyonu ve bağımsız düzgün $\alpha$, $\xi_i$, $\eta_j$, $\lambda_{ij}$ değişkenleriyle, $X_{ij} = F(\alpha, \xi_i, \eta_j, \lambda_{ij})$ dizisiyle aynı dağılıma sahip olduğunu ispatladı [@aldous1981]. Sıfırlardan ve birlerden oluşan simetrik diziler için, satırlar ve sütunlar için aynı permütasyonla, benzer bir biçim vardır. P. Diaconis ve S. Janson bunun çizge limitleri teorisiyle aynı teori olduğunu gösterdi [@diaconisjanson2008]. Dağılımı köşelerin adlarına bağlı olmayan rastgele bir sonsuz çizge alın. Bu çizge $\mathbb{G}(\infty, W)$ çizgelerinin bir karışımıdır: önce $W$ rastgele seçilir, sonra çizge. Bu, de Finetti'nin değiştirilebilir diziler hakkındaki teoremini genelleştirir. Bu sonuçları ifade ediyoruz ve ispatlamıyoruz.

Üçüncü bir betimleme yalnızca yoğunlukları kullanır. Bir $W$ grafonu için $H \mapsto t(H, W)$ dönüşümü bir sayı listesidir ve @thm:glim-equivalence gereğince $W$'yi 0 kesim uzaklığı farkıyla belirler. Bölüm 10, grafonun yerine böyle listelerle çalışır.

::: check chk:glim-status
1. Döngüsü olmayan hiçbir çizge neden zorlayıcı çizge değildir?
2. @prop:glim-forcing gereğince üçgen bir zorlayıcı çizge değildir. Bunu doğrudan kontrol edin: $r_1$, $[0, \frac{1}{2})$ üzerinde $r_1 = 1$ ve başka yerlerde $-1$ olsun; $r_2$, $[0, \frac{1}{4}) \cup [\frac{1}{2}, \frac{3}{4})$ üzerinde $r_2 = 1$ ve başka yerlerde $-1$ olsun; $W(x, y) = \frac{1}{2} + \frac{1}{4} r_1(x) r_1(y) - \frac{1}{4} r_2(x) r_2(y)$ olsun. $t(K_3, W) = \frac{1}{8}$ olduğunu gösterin.
3. Sonsuz bir W-rastgele çizgenin $X_{ij}$ dizisinde grafon, Aldous'un formülündeki değişkenlerden hangilerini kullanır?
:::
