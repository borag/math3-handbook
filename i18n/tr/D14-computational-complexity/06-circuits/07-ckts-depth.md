---
title: Derinlik
source: content/D14-computational-complexity/06-circuits/07-ckts-depth.md
source_hash: "84bd275c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her kapının küçük bir işlemci olduğunu ve bir katmanın bütün kapılarının aynı anda çalıştığını varsayalım. Bu durumda zaman, devrenin derinliğidir; büyüklük ise işlemcilerin sayısıdır. Hangi problemler $n$'den çok daha küçük bir derinlikte çözülebilir?

## Düzgün aileler

Şimdiye kadar bir devre ailesi her şeyi, karar verilemez bilgiyi de içerebiliyordu. Devreleri makine sınıflarıyla karşılaştırmak için onları bir makine kurmalıdır.

::: definition def:ckts-nc (NC ve AC sınıfları) {lean="none: Mathlib has no Boolean circuits"}
Bir makine $C_n$'nin kodunu $1^n$'den $O(\log n)$ alanda hesaplıyorsa, bir $C_0, C_1, \dots$ devre ailesine *logaritmik alanda düzgün* denir. O zaman büyüklüğü polinomdur.

1. $i \geq 1$ için $\mathrm{NC}^i$, derinliği $O((\log n)^i)$ olan logaritmik alanda düzgün bir devre ailesinin karar verdiği kümelerin sınıfı olsun. $\mathrm{NC} = \bigcup_{i \geq 1} \mathrm{NC}^i$ birleşimine **NC sınıfı** (class NC) denir.
2. $i \geq 0$ için $\mathrm{AC}^i$, kapılar $\neg$ ile herhangi bir sonlu sayıda düğümü olan $\wedge$ ve $\vee$ kapıları olduğunda ve derinlik $O((\log n)^i)$ olduğunda elde ettiğimiz sınıf olsun. Özel olarak $\mathrm{AC}^0$, sabit derinlikli, böyle kapılı, logaritmik alanda düzgün devreleri olan kümelerin sınıfıdır ve ona **AC⁰ sınıfı** (class AC⁰) denir.
:::

Önceki gibi, burada $\log n$ en az $1$ demektir.

::: proposition prop:ckts-nc-ac (NC ve AC) {lean="none: Mathlib has no Boolean circuits"}
$i \geq 1$ için $\mathrm{NC}^i \subseteq \mathrm{AC}^i \subseteq \mathrm{NC}^{i+1}$, ayrıca $\mathrm{AC}^0 \subseteq \mathrm{NC}^1$ ve $\mathrm{NC} \subseteq \mathrm{P}$ olur.
:::

::: proof
İki girdili her kapı, $\neg$, $\wedge$ ve $\vee$ ile derinliği en çok $3$ olan bir devredir. Tersine, $\mathrm{AC}^i$'deki bir ailede bir kapının polinom sayıda düğümü vardır. Derinliği $O(\log n)$ olan dengeli bir ikili ağaç onun yerini alır, dolayısıyla derinlik bir $O(\log n)$ çarpanıyla büyür. Bir makine her iki değişikliği, kodu okurken logaritmik alanda yapar. @prop:spcx-log-composition gereğince yeni aile logaritmik alanda düzgündür. Son kapsama için bir makine $C_{|x|}$'in kodunu polinom zamanda yazar ve değerini hesaplar.
:::

::: example ex:ckts-parity-depth (Parite ve toplama)
$n - 1$ tane $\oplus$ kapısından oluşan dengeli bir ağaç, $n \geq 1$ bitin paritesini $\lceil \log n \rceil$ derinliğinde hesaplar. Demek ki birlerinin sayısı tek sayı olan kelimelerin kümesi $\mathrm{NC}^1$ içindedir. @exr:ckts-adder içindeki, iki sayının toplamı için olan devrenin derinliği $n$ ile orantılıdır, çünkü her elde bir öncekini bekler.
:::

## İki devre sınıfı arasında

::: theorem thm:ckts-nl-nc (Küçük derinlik ve küçük alan) {lean="none: Mathlib has neither Boolean circuits nor space classes"}
$\mathrm{NC}^1 \subseteq \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{AC}^1 \subseteq \mathrm{NC}^2$.
:::

Bu bağlantıyı Borodin buldu [@borodin1977]. Birinci kapsama, bir devrenin değerini bütün değerleri saklamadan hesaplar. Üçüncüsü bir matrisin karesini alır.

::: proof
*$\mathrm{NC}^1 \subseteq \mathrm{L}$.* $C_n$ devrelerinin derinliği en çok $d = O(\log n)$ olsun. Bir makine $C_n$'nin değerini çıktıdan başlayarak derinlik öncelikli hesaplar. Şimdiki düğüme giden yoldaki bütün kapıların numaralarını saklamak her düzey için $O(\log n)$ hücre, toplam $O(\log^2 n)$ hücre isterdi. Bunun yerine makine her düzey için, yolun birinci düğüme mi yoksa ikinci düğüme mi gittiğini söyleyen bir bit saklar. İkinciye gidiyorsa makine birincinin, o sırada bilinen değerini de saklar. Bunlar $O(\log n)$ hücredir.

Şimdiki düğümü bulmak için makine çıktıdan başlar ve saklanan yönleri izler. Aynı anda yalnızca bir kapı numarası tutar. $C_n$'nin kodunun bir harfine ihtiyaç duyduğu her seferinde, @prop:spcx-log-composition içindeki gibi, kodu baştan yeniden hesaplar ve öbür harfleri atar. Bir düğümün değeri bilindiğinde makine bir düzey geri gider. Yol birinci düğüme gitmişse değeri saklar ve ikinci düğüme döner. Yol ikinci düğüme gitmişse artık her iki değeri bilir ve kapının değerini hesaplar.

*$\mathrm{NL} \subseteq \mathrm{AC}^1$.* Nondeterministik bir $N$ makinesi $A$'ya $O(\log n)$ alanda karar versin. @thm:spcx-path-nl-complete teoreminin ispatındaki gibi, $N$'nin tek bir kabul konfigürasyonu vardır ve uzunluğu $n$ olan kelimelerdeki konfigürasyonları, hepsi aynı $m = O(\log n)$ uzunluğunda olan kelimelerdir. Demek ki $V = 2^m$ olası konfigürasyon vardır ve bu sayı $n$'ye göre polinomdur. Bir konfigürasyon girdi kafasının konumunu içerir. Bu yüzden iki $u, v$ konfigürasyonu için “$v$, $u$'dan bir adımda çıkar” önermesi $x$'in en çok bir harfine bağlıdır. $M_0[u, v]$, $u = v$ ise $1$, aksi hâlde bu önermenin değeri olsun. Bu, $0$, $1$, $x_i$ ve $\neg x_i$'den biridir. $j = 0, \dots, m - 1$ için şöyle tanımlayın:
$$ M_{j+1}[u, v] = \bigvee_w \bigl( M_j[u, w] \wedge M_j[w, v] \bigr) . $$ {#eq:ckts-squaring}
$j$ üzerinden tümevarımla, $M_j[u, v] = 1$ ancak ve ancak $u$'dan $v$'ye en çok $2^j$ adımlı bir yol varsa doğrudur. En kısa bir yolun $V = 2^m$'den az adımı vardır. Demek ki $N$, $x$'i ancak ve ancak $u_0$ başlangıç konfigürasyonu ve $u_1$ kabul konfigürasyonu için $M_m[u_0, u_1] = 1$ ise kabul eder.

$m$ kare almanın her birinin derinliği $2$'dir ve girdilerin değillemeleri $1$ ekler. Böylece derinlik $2m + 1 = O(\log n)$ ve büyüklük polinomdur. Bir kapının numarası $j$, $u$, $v$ ve $w$ cinsinden açık bir ifadedir ve $N$'nin bir adımını test etmek kolaydır. Demek ki aile logaritmik alanda düzgündür. Öbür kapsamalar bilinmektedir.
:::

::: example ex:ckts-squaring (Sekiz köşe arasındaki yollar)
$8$ köşeli bir çizge, köşegeninde birler olan tablosuyla verilsin. Üç kare alma, en çok $8$ adımlı bütün yolları verir. Ayrıtlar yalnızca $1 \to 2 \to \dots \to 8$ ise, $1$ köşesi $0$, $1$, $2$ ve $3$ kare almadan sonra sırasıyla $2$, $3$, $5$ ve $8$'e kadar olan köşelere ulaşır (@fig:ckts-squaring).

Her kapıya iki girdiyle, bir çarpımın bir elemanı, bir ağaçta $8$ tane $\wedge$ kapısı ve $7$ tane $\vee$ kapısı ister. Demek ki bir kare almanın, $1 + 3 = 4$ derinliğinde $64 \cdot 15 = 960$ kapısı vardır. Bütün devrenin $2880$ kapısı ve $12$ derinliği vardır.
:::

::: figure fig:ckts-squaring {fig=d14-ckts-squaring width=0.95}
Sekiz köşeli yol için dört tablo, $M_0, M_1, M_2, M_3$. $u$ satırı ile $v$ sütunundaki dolu bir kare, $v$'ye $u$'dan sırasıyla en çok $1$, $2$, $4$ ya da $8$ adımda ulaşılabildiği anlamına gelir.
:::

## Direnen problemler

::: proposition prop:ckts-p-complete (P-tam kümeler ve NC) {lean="none: Mathlib has no Boolean circuits"}
Bir P-tam küme $\mathrm{NC}$ içindeyse $\mathrm{P} = \mathrm{NC}$ olur.
:::

::: proof
$B$ P-tam ve $B \in \mathrm{NC}$ olsun. Her $A \in \mathrm{P}$ için $A \leq_{\ell} B$'dir ve $\mathrm{NC}$, logaritmik alanlı indirgemeler altında kapalıdır (@exr:ckts-nc-closed). Demek ki $A \in \mathrm{NC}$ olur.
:::

Demek ki bir problemin P-tam olduğunun bir ispatı, paralel işlemcilerin pek yardımcı olmadığının bir işaretidir. Devre değeri problemi ilk örnektir: bir devrenin değerini hesaplamak, katmanları birbiri ardına gerektirir gibi görünür. Bu kitabın hiçbir teoremi $\mathrm{P} = \mathrm{NC}$ olup olmadığına, hatta $\mathrm{NC}^1 = \mathrm{NP}$ olup olmadığına karar vermez.

::: check chk:ckts-depth
1. @thm:ckts-nl-nc teoreminin ispatında, derinliği $d$ olan bir devrenin değeri hesaplanırken makine yol için en çok kaç bit saklar?
2. @ex:ckts-squaring içinde $4 \to 5$ ayrıtını kaldırırsak hangi $M_1[u, v]$ elemanları değişir?
3. $\mathrm{NC}$ içindeki bir devrenin düzeyleri, tek işlemcili bir makinenin zamanını neden sınırlamaz?
:::
