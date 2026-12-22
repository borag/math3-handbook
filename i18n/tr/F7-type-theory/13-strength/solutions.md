---
title: Çözümler
source: content/F7-type-theory/13-strength/solutions.md
source_hash: "5dc2667c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tstr-ways
1. Koşul 1, bütün kapalı terimlerin normalleştiğini söyler ve 2. ile 3. koşullarla birlikte $\mathrm{Con}_T$'yi, Peano aritmetiğinin denetleyebileceği bir ispatla verir. $T$, 1. koşulu ispatlasaydı $\mathrm{Con}_T$'yi ispatlardı ve bu, @prop:tstr-second-incompleteness ile çelişirdi. Bu yüzden $S$, $T$'den daha fazlasını ispatlamalıdır.
2. Evet, $S$ Peano aritmetiğini yorumluyorsa. $\neg\mathrm{Con}_T$ cümlesi bir türetimin var olduğunu söyler. Peano aritmetiği, bu cümle doğruysa $S$'nin onu ispatladığını ispatlar ve $S$'nin $\mathrm{Con}_T$'yi ispatladığını da ispatlar. Böylece $\neg\mathrm{Con}_T$'nin $S$'yi tutarsız yaptığını ispatlar. Bu da $\mathrm{Con}_S \to \mathrm{Con}_T$ demektir.
:::

::: answer chk:tstr-canonicity
1. $h$ başı durumunda: aksiyom yoktur, dolayısıyla $h$ bir aksiyom değildir. Aksiyom olsaydı $h$, kuralı olmayan bir sabit olabilirdi ve terim normal olurdu.
2. Evet. Bir β-adımı $\underline{3}$ sayı terimini verir ve `tstr -canon` `numeral 3` yazdırır. Bir aksiyom, bir hesaplamayı ancak bir kural onun değerine ihtiyaç duyduğunda durdurur. Bir özyineleyicinin ana öncülü bunun bir örneğidir.
:::

::: answer chk:tstr-set-model
1. Her önermenin değeri $\emptyset$ ya da $\{\emptyset\}$'dir, yani en çok bir elemanlı bir kümedir. Onun iki ispatı bu kümenin elemanlarıdır, dolayısıyla ikisi de aynı $\emptyset$ elemanıdır.
2. $n = 1$. $k = 1$ için koşullar $0 \ge 0$ ve $1$'in $n$'yi bölmesidir, bu yüzden her $n$ uygundur. Tek elemanlı bir küme üzerinde tek bir fonksiyon, birim fonksiyon vardır ve $f^0 = f^1$ olur.
:::

::: answer chk:tstr-strength
1. `PSet.mk` kurucusu argüman olarak bir `α : Type 0` tipi alır. `α : Type 0` tipi `Type 1`'in bir terimidir ve bir tümevarımsal tip, argümanlarının tiplerini içeren bir evrende bulunmalıdır. Bu yüzden `PSet.{0}` ve onun bölümü `ZFSet.{0}`, `Type 1` içinde bulunur.
2. Madde 1, $n = 3$ ile $\mathrm{CIC}_3$'ün modelini $\mathsf{ZFC}_2$ içinde kurar, dolayısıyla iki erişilemez kardinal kullanır: $\kappa_0 < \kappa_1$.
:::

::: answer chk:tstr-weak
1. $\mathrm{sup}$'un indisi bir tip üzerinde dolaşmalıdır. Bütün tiplerin koleksiyonu bir tip değildir, çünkü $\mathrm{Type} : \mathrm{Type}$ tutarsızdır. Bu yüzden $A$, $U$ içindeki küçük tipler üzerinde dolaşır. O zaman $V$ bir tiptir ama $U$ içinde değildir.
2. Eşitlik koşulunun iki parçası vardır: her $f\,a$ bir $g\,b$'ye eşittir ve her $g\,b$ bir $f\,a$'ya eşittir. $a : \bot$ ve $b : \bot$ yoktur, bu yüzden iki parça da denetlenecek hiçbir durum olmadan sağlanır.
:::

::: answer chk:tstr-link-f3
1. F3'te $\alpha < \beta$ için $V_\alpha \subseteq V_\beta$ olur, bu yüzden düşük bir aşamadaki bir küme her üst aşamanın elemanıdır. Lean'de her terimin tek bir tipi vardır, bu yüzden `A : Type 0` tipi `Type 1`'in bir terimi değildir. `ULift` dönüşümü onun `Type 1` içinde bir kopyasını yapar.
2. Evet. İspatsız verilen @prop:tstr-lean-zfc gereğince, üç evrenli Lean, $\mathsf{ZFC}_1$'in bir kodlaması ile $\mathrm{Con}_{\mathsf{ZFC}_1}$'i ispatlar ve kodlama, Lean'in üç aksiyomundan başka aksiyom gerektirmez. Lean'in evrenleri erişilemez kardinalin yerini alır.
:::

## Çözümler

::: solution exr:tstr-two-sets
$X$ üzerindeki bir $f$ fonksiyonunu $f(0)\,f(1)$ listesi olarak yazın. O zaman $[\![o \to o]\!]$ kümesinin dört elemanı vardır: $00$, $10$, $01$ ve $11$. Bunlar sırasıyla sabit $0$, yer değiştirme, birim ve sabit $1$ fonksiyonlarıdır. $[\![o \times o]\!]$ kümesinin dört ikilisi vardır: $(0, 0)$, $(0, 1)$, $(1, 0)$ ve $(1, 1)$. Buradan $|[\![(o \to o) \times o]\!]| = 4 \cdot 2 = 8$ olur. $[\![o + o]\!]$ kümesinin dört elemanı vardır: $\mathrm{inl}\,0$, $\mathrm{inl}\,1$, $\mathrm{inr}\,0$ ve $\mathrm{inr}\,1$. Bu yüzden $|[\![o \to o + o]\!]| = 4^2 = 16$ olur.
:::

::: solution exr:tstr-stuck-double
`tstr -canon 'double (choice Nat (Nonempty.intro Nat 1))'` komutu şunu yazdırır:

```text
1  δ double, β, δ Nat.add, β, β  ⇒  Nat.rec.{1} (λ(_ : Nat). Nat) (choice Nat (Nonempty.intro Nat 1)) (λ(k : Nat). λ(ih : Nat). Nat.succ ih) (choice Nat (Nonempty.intro Nat 1))
stuck after 0 succ: choice blocks the reduction
```

Tur 1 durur ve hiçbir `Nat.succ` saymaz. `double n` terimi `Nat.add n n` biçimine açılır ve `Nat.add`, ikinci argümanı üzerinde özyineleme yapar. Burada ikinci argüman `choice Nat (Nonempty.intro Nat 1)` terimidir, yani `Nat.rec`'in ana öncülüdür ve başı `choice` aksiyomudur. @sec:tstr-canonicity içindeki `Nat.add (choice Nat p) 1` teriminde ana öncül $1$ sayı terimiydi ve bu, durmadan önce bir `Nat.succ` verdi.
:::

::: solution exr:tstr-stronger
$\mathsf{PA}_2$, Peano aritmetiğinden daha güçlüdür. Bölüm 6'daki @fig:girsn-strength gösterdiği gibi, Peano aritmetiği T sistemindeki bütün terimlerin normalleşmesinin $\mathrm{Con}_{\mathsf{PA}}$'yı gerektirdiğini ispatlar. Tait'in bu normalleşme ispatı (@exr:stlc-tait1967), bütün $A$ tipleri için $\mathrm{Red}_A$ kümelerini aynı anda kullanır. Bunları $\mathsf{PA}_2$ içinde kavrama tek bir ikililer kümesi olarak verir. Bu yüzden $\mathsf{PA}_2$, $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar.

$\mathsf{ZFC}_1$, ZFC'den daha güçlüdür. @thm:cum-inaccessible-model gereğince erişilemez bir $\kappa$ için $V_\kappa$, ZFC'nin bir modelidir, bu yüzden $\mathsf{ZFC}_1$, $\mathrm{Con}_{\mathsf{ZFC}}$'yi ispatlar.

Lean, ZFC'den daha güçlüdür; bu, ispatsız verilen @prop:tstr-lean-zfc ile görülür.

Üçüncü hâlin olmazlığı ve TTDA ile $\mathrm{CIC}_3$, Werner'in Teorem 20'sine göre $n = 1$ ile $\mathsf{ZFC}_1$'i kodlar. Werner bunu öngörür, bu yüzden $\mathrm{CIC}_3$ en az $\mathsf{ZFC}_1$ kadar güçlü olurdu. Carneiro kodlamayı, $\mathrm{CIC}_3$ içinde $\mathrm{Con}_{\mathsf{ZFC}_1}$'in bir ispatı olarak okur ve bu iddia $\mathrm{CIC}_3$'ü daha güçlü yapar [@carneiro2019]. Madde 1, $n = 3$ ile onu yukarıdan sınırlar: $\mathsf{ZFC}_2$ tutarlıysa $\mathrm{CIC}_3$ de tutarlıdır.
:::

::: solution exr:tstr-count-functionals
$|[\![(o \to o) \to o]\!]| = 2^4 = 16$ ve $|[\![(o \to o) \to o \to o]\!]| = 4^4 = 256$'dır; bunları `tstr -card '(o->o)->o'` ve `tstr -card '(o->o)->o->o'` komutları yazdırır. @thm:tstr-set-model gereğince $N$ tipinden kapalı bir terimin değeri, normal biçiminin değeridir. @lem:stlc-closed-normal gereğince normal biçimi bir $\overline{n}$ sayı terimidir ya da $\lambda f{:}o \to o.f$ terimidir ve sonuncunun değeri, $\overline{1}$'in değeri olan $f \mapsto f$'dir. $\overline{n}$'nin değeri $f \mapsto f^n$'dir ve bu, @sec:tstr-set-model içindeki tablonun $n$ satırıdır. Bu tabloda üç farklı satır vardır: $0$'ın satırı, tek sayıların satırları ve $2$'den başlayan çift sayıların satırları. Yani 256 elemandan üçü kapalı terimlerin değeridir.
:::

::: solution exr:tstr-canonicity-bool
$t : \mathrm{Bool}$ kapalı olsun. @thm:cic-sn ve @thm:cic-subject-reduction gereğince $t$, kapalı bir normal $t' : \mathrm{Bool}$ terimine indirgenir. @thm:tstr-canonicity ispatındaki şekil lemması gereğince $t'$, argümanlara uygulanmış bir `Bool` kurucusudur. $\mathrm{Bool.true}$ ve $\mathrm{Bool.false}$ kurucuları argüman almaz, dolayısıyla $t'$ bunlardan biridir ve $t \equiv t'$ olur. İki kurucu farklı normal biçimlerdir, bu yüzden @thm:cic-confluence gereğince tanımsal olarak eşit değildir ve $t$ bunlardan tek bir tanesine eşittir.
:::

::: solution exr:tstr-propext-model
Tip, bir önermeye giden bir Π-tipidir. @sec:tstr-set-model kısmındaki okumaya göre değeri, ancak ve ancak bütün $a, b \in \{\emptyset, \{\emptyset\}\}$ için $[\![(a \leftrightarrow b) \to a = b]\!]$ boş değilse $\{\emptyset\}$'dir. Bu iç tip yine bir önermeye giden bir Π-tipidir ve $[\![a \leftrightarrow b]\!]$ boşsa ya da $[\![a = b]\!]$ boş değilse değeri $\{\emptyset\}$'dir. $[\![a \leftrightarrow b]\!]$ boş değilse $a$ ve $b$ ikisi de boştur ya da ikisi de boş değildir, dolayısıyla $a = b$ ve $[\![a = b]\!] = \{\emptyset\}$ olur. Yani her iç tipin değeri $\{\emptyset\}$'dir ve `propext` tipinin değeri de öyledir.

İkinci tip için $a \in \{\emptyset, \{\emptyset\}\}$ alın. Burada $[\![\mathrm{True}]\!] = \{\emptyset\}$ ve $[\![\mathrm{False}]\!] = \emptyset$'dir. $a = \{\emptyset\}$ ise $[\![a = \mathrm{True}]\!] = \{\emptyset\}$ olur ve tikel evetlemenin sol tarafının bir elemanı vardır. $a = \emptyset$ ise sağ tarafın bir elemanı vardır. Yani her $a$ için tikel evetleme boş değildir ve Π-tipinin değeri $\{\emptyset\}$'dir. Modeldeki ispat iki duruma ayrılır ve ZFC'nin klasik mantığı buna izin verir.
:::

::: solution exr:tstr-uip-model
UIP şunu söyler: bütün $A$, bütün $a, b : A$ ve bütün $p, q : \mathrm{Id}_A(a, b)$ için $\mathrm{Id}(p, q)$ tipinin bir elemanı vardır. Modelde $p$ ve $q$, $[\![\mathrm{Id}_A(a, b)]\!] \subseteq \{\emptyset\}$ kümesinin elemanlarıdır, dolayısıyla $p = q = \emptyset$ ve $[\![\mathrm{Id}(p, q)]\!] = \{\emptyset\}$ olur. Çarpımın her çarpanının bir elemanı vardır, bu yüzden çarpımın da vardır. Özdeşlik tiplerinin kuralları sağlanır: $\mathrm{refl}_a$'nın değeri $\emptyset$'dir ve J, değere yalnızca $\mathrm{Id}_A(a, b)$'nin bir elemanında ihtiyaç duyar. Orada $a = b$ ve ispat $\emptyset$'dir, yani $\mathrm{refl}_a$'nın değeridir. Böylece J, argümanının $\mathrm{refl}$'deki değerini alır.

UIP'nin değillemesi, UIP'den $\bot$'a giden Π-tipidir. UIP'nin değeri boş değildir ve $[\![\bot]\!] = \emptyset$'dir, dolayısıyla değillemenin değeri $\emptyset$'dir ve bu tipte kapalı bir terim yoktur. @thm:idty-hofmann-streicher gereğince UIP'nin de ispatı yoktur. Yani UIP kurallardan bağımsızdır: ne UIP ne de değillemesi ispatlanabilir. Bir teori, Lean'in yaptığı gibi UIP'yi ekleyebilir ya da Bölüm 11'deki univalence gibi ona aykırı bir ilke ekleyebilir.
:::

::: solution exr:tstr-separate-k3
$k = 3$ için koşullar $m \ge 2$ ve $1$, $2$, $3$'ün $n - m$'yi bölmesidir, yani $6$'nın $n - m$'yi bölmesidir. $m < n \le 10$ ile çiftler $(2, 8)$, $(3, 9)$ ve $(4, 10)$'dur. $f : 0 \mapsto 1 \mapsto 2 \mapsto 0$ döngüsü için $f^3$ birim fonksiyondur, dolayısıyla $f^8 = f^2$ olur. $g(x) = \min(x + 1, 2)$ için $g^2$ her noktayı $2$'ye gönderir, $g^8$ de öyle. Her iki durumda da $f^2 = f^8$ olur, önerme de bunu söyler.
:::

::: solution exr:tstr-existence
@thm:cic-sn gereğince $p$, aynı tipte kapalı bir normal terime indirgenir. @thm:tstr-canonicity ispatındaki şekil lemması gereğince bu terim, $m : \mathrm{Nat}$ ve $q : \mathrm{Nat.add}\,m\,m = \underline{6}$ olmak üzere $\mathrm{Exists.intro}\,m\,q$ biçimindedir. $m$ terimi kapalı ve normaldir, bu yüzden bir $\underline{j}$ sayı terimidir. $q$ ispatı `Eq` tipinden kapalı bir normal terimdir, dolayısıyla $\mathrm{Eq.refl}$'dir ve tipi $\mathrm{Nat.add}\,\underline{j}\,\underline{j} \equiv \underline{6}$ olmasını zorunlu kılar. Kanoniklik gereğince bu yalnızca $j = 3$ için doğrudur. Yani program $p$'yi normalleştirir ve `Exists.intro`'nun ilk argümanını okur; bu argüman $\underline{3}$'tür.

Program hesabın dışında çalışır: `Exists` özyineleyicisi yalnızca `Prop` içine eleme yapar, bu yüzden hesabın hiçbir terimi $m$'yi çıkaramaz. `Classical.choice` ile $p$'nin normal biçimi, @prop:tstr-choice-breaks-canonicity içindeki gibi bir aksiyomda takılabilir: ana öncülünün başında aksiyom bulunan bir özyineleyici. O zaman terim $\mathrm{Exists.intro}\,m\,q$ biçiminde değildir ve programın okuyacağı bir tanık yoktur.
:::

::: solution exr:tstr-sound-compute
`TestSound` testi, `tstr.Terms` içindeki her terimde $k = 1, 2, 3$ için `Sound`'u çalıştırır ve her terimle normal biçiminin her ortamda eşit değere sahip olduğunu kontrol eder. `tstr -k 2 -sound` komutu @sec:tstr-set-model içindeki tabloyu yazdırır ve `go test ./F7/tstr/` geçer.

$k = 2$ için `2` ve `mult 2 2` terimlerinin normal biçimleri $\overline{2}$ ve $\overline{4}$'tür ve bunlar farklıdır, ama aynı değeri alırlar. Önerme bunu öngörür: $m = 2 \ge k - 1 = 1$ ve $1$ ile $2$, $n - m = 2$'yi böler. `Predicted(2, 2, 4)` doğru döndürür ve `tstr -k 2 -table 5` tablosundaki $2$ ve $4$ satırları eşittir. `2 2 2` teriminden gelen $(2, 16)$ ve $(4, 16)$ çiftleri de kuralın öngördüğü gibi eşit değer alır. `TestPredicted` testi kuralı $k \le 3$, $m \le 14$ ve $n \le 16$ için hesaplanan değerlerle karşılaştırır.
:::

::: solution exr:tstr-lean-zfset
İki komut şunu yazdırır:

```text
ZFSet.{u} : Type (u + 1)
Cardinal.IsInaccessible.univ : Cardinal.univ.{u_1, u_2}.IsInaccessible
```

Yani `ZFSet.{u}`, `Type (u + 1)` içinde bulunur; bu, `PSet.mk`'nin dal olarak aldığı `α : Type u` tiplerinden bir evren yukarıdır. Teorem, `Cardinal.univ.{u_1, u_2}` kardinalinin erişilemez olduğunu söyler. Bu kardinal, `Cardinal.{u_1}` tipinin kardinalinin daha yüksek bir evrene yükseltilmiş hâlidir. İspat, teoremi 0 ve 1 düzeylerinde ve `Cardinal.mk_cardinal` ile kullanır:

```lean
import Mathlib

example : Type 1 := ZFSet.{0}

example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} :=
  Cardinal.IsInaccessible.univ

example : Cardinal.mk Cardinal.{0} = Cardinal.univ.{0, 1} :=
  Cardinal.mk_cardinal
```

Mathlib'li Lean 4.36.0 üç örneği de kabul eder. Küme modelinde `Type 0`, $V_{\kappa_0}$'dır ve `Type 0`'ın kardinalleri $\kappa_0$'ın altındaki kardinallerdir. Dolayısıyla `Cardinal.univ.{0, 1}`, @fig:tstr-universes içindeki $\kappa_0$ olarak okunur; `Type 1`'in bir elemanıdır ve Lean onun erişilemez olduğunu ispatlar.
:::

::: solution exr:tstr-system-t
$u$, $\mathbb{N}$ tipinden kapalı bir normal terim olsun ve $h$ bir uygulama olmamak üzere $u = h\,a_1 \cdots a_k$ yazın. $u$ kapalı olduğundan $h$ bir değişken değildir. $h$ bir λ ise $k = 0$ bir ok tipi verirdi, $k > 0$ ise bir β-redeksi verirdi. $h = R_A$ ise bütün argümanları vardır ve sonuncusu olan $a_3$, $\mathbb{N}$ tipinden, $u$'dan küçük, kapalı bir normal terimdir. Boyut üzerinde tümevarımla $a_3$, $0$ ya da $S\,n$ biçimindedir, dolayısıyla $R_A$'nın bir adımı $u$'ya uygulanır ve bu normalliğe aykırıdır. Yani $h$, $k = 0$ ile $0$'dır ya da $k = 1$ ile $S$'dir ve $a_1$, $\mathbb{N}$ tipinden kapalı bir normal terimdir. Tümevarımla $u$ bir sayı terimidir.

T sisteminin her tipli terimi @exr:stlc-tait1967 gereğince güçlü normalleşendir ve indirgeme tipleri ile kapalılığı korur. Bu yüzden $\mathbb{N}$ tipinden her kapalı terim bir sayı terimine indirgenir. T sisteminin konfluentliği sayı terimini tek yapar.

Tek bir kapalı $t$ terimi için Peano aritmetiği, $t$'nin her alt teriminin indirgenebilirliğini ispatlar, çünkü $t$'nin sonlu sayıda tipi vardır ve bu tipler için $\mathrm{Red}_A$ kümeleri sabit formüllerle verilir. Yani $t$'nin bir sayı terimine indirgendiğini ispatlar. Bunu bütün kapalı terimler için aynı anda ispatladığını varsayın. O zaman $i$'yi, $t_i\,\underline{i}$'nin sayı teriminden bir fazlasına gönderen $d$ fonksiyonunun tam olduğu ispatlanabilirdi. Burada $t_i$, kodu $i$ olan $\mathbb{N} \to \mathbb{N}$ tipli kapalı terimdir. @thm:indt-system-t-pa gereğince bir $t_j$, $d$'yi tanımlar ve o zaman $d(j)$ hem $t_j\,\underline{j}$'nin sayı terimi hem de ondan bir fazlası olur.
:::

::: solution exr:tstr-set-model-sums
$[\![A \times B]\!] = [\![A]\!] \times [\![B]\!]$ ve $[\![A + B]\!] = (\{0\} \times [\![A]\!]) \cup (\{1\} \times [\![B]\!])$ olarak okuyun. Değerler $[\![\langle M, N \rangle]\!]\rho = ([\![M]\!]\rho, [\![N]\!]\rho)$ biçimindedir. $[\![\mathrm{fst}\,M]\!]\rho$ ve $[\![\mathrm{snd}\,M]\!]\rho$, $[\![M]\!]\rho$'nun birinci ve ikinci bileşenidir; $[\![\mathrm{inl}\,M]\!]\rho = (0, [\![M]\!]\rho)$ ve $[\![\mathrm{inr}\,M]\!]\rho = (1, [\![M]\!]\rho)$'dur. $\mathrm{case}\,M\,\mathrm{of}\,\mathrm{inl}\,x \Rightarrow N_1 \mid \mathrm{inr}\,y \Rightarrow N_2$ için değer, $[\![M]\!]\rho = (0, a)$ ise $[\![N_1]\!]\rho[x \mapsto a]$, $[\![M]\!]\rho = (1, b)$ ise $[\![N_2]\!]\rho[y \mapsto b]$'dir.

Madde 1 aynı tümevarımla genişler: her yeni terimin değeri tipinin kümesindedir. Yerine koyma lemması da tümevarımla genişler. Yeni biçimlerde iki taraf da parçaların değerlerine aynı işlemi uygular ve bir case içinde $x$ ile $y$ bağlı değişkenleri λ'daki gibi ele alınır. O zaman β-kuralları sağlanır: $[\![\mathrm{fst}\,\langle M, N \rangle]\!]\rho$, $([\![M]\!]\rho, [\![N]\!]\rho)$ ikilisinin ilk bileşenidir, yani $[\![M]\!]\rho$'dur; $\mathrm{snd}$ için de aynıdır. $\mathrm{inl}\,M$ üzerinde bir case için değer $[\![N_1]\!]\rho[x \mapsto [\![M]\!]\rho]$'dur ve yerine koyma lemması gereğince bu, $[\![N_1[x := M]]\!]\rho$'dur. $\mathrm{inr}\,M$ üzerindeki case de aynıdır. Bir terimin içindeki bir adım, teoremin ispatındaki gibi değeri korur.
:::

::: solution exr:tstr-em-model
$p \in \{\emptyset, \{\emptyset\}\}$ alın. $p = \{\emptyset\}$ ise $p \vee \neg p$'nin sol tarafının $\emptyset$ elemanı vardır. $p = \emptyset$ ise $\neg p$, boş $[\![p]\!]$ kümesi üzerinde bir önermeye giden $p \to \bot$ Π-tipidir, bu yüzden değeri $\{\emptyset\}$'dir ve sağ tarafın bir elemanı vardır. Yani her $p$ için $p \vee \neg p$ boş değildir ve Π-tipinin değeri $\{\emptyset\}$'dir.

Bu, Diaconescu teoremi ile uyumludur. @thm:lkern-diaconescu gereğince `propext`, `Classical.choice` ve fonksiyon genişlemesi üçüncü hâlin olmazlığını ispatlar. İlk ikisi modelde @prop:tstr-axioms-sound gereğince sağlanır, fonksiyon genişlemesi de fonksiyonlar küme fonksiyonları olarak okunduğu için sağlanır. O zaman aksiyomların sağlam bir modeli üçüncü hâlin olmazlığını da sağlamalıdır. Doğrudan ispat, ZFC'de klasik mantık olan $p$ üzerindeki durum ayrımını kullanır.
:::

::: solution exr:tstr-quot-stuck
Terimin tipi `Nat`'tır, çünkü `fun _ _ => Nat` motifi sabittir, ve terim kapalıdır. `Eq.rec` üzerinde bir ι-adımı, ana öncül `h`'nin `Eq.refl`'e indirgenmesini ister. `h`'nin başı, indirgeme kuralı olmayan bir aksiyom olan `Quot.sound`'dur, bu yüzden `h`, `Eq.refl`'e indirgenmez. Lean, iki indis tanımsal olarak eşitse de, yani `Quot.mk r true ≡ Quot.mk r false` ise de ι-adımını kabul eder. `Quot.mk`'nin indirgeme kuralı yoktur, bu yüzden bu iki terim ancak `true ≡ false` ise eşittir. Bunlar `Bool`'un farklı kurucularıdır, dolayısıyla @thm:cic-confluence teoreminin 1. maddesi gereğince eşit değildir. Yani terim, başında `Eq.rec` olacak biçimde takılır ve @prop:tstr-choice-breaks-canonicity ispatındaki gibi bir sayı terimiyle ortak indirgenmiş hâli yoktur.

Lean 4.36.0'da, terime `q` adı verildiğinde, `#reduce q` `h ▸ 5` yazdırır ve `#print axioms q` `[Quot.sound]` listeler. `q = 5` için `rfl` ispatı tip uyuşmazlığıyla başarısız olur ve `decide`, `q.beq 5` içinde takılır. @sec:tstr-canonicity içindeki gibi önerme yine de doğrudur:

```lean
def r : Bool → Bool → Prop := fun _ _ => True

theorem h : Quot.mk r true = Quot.mk r false := Quot.sound trivial

def q : Nat := @Eq.rec (Quot r) (Quot.mk r true) (fun _ _ => Nat) 5 (Quot.mk r false) h

example : q = 5 := by simp [q]
```
:::

::: solution exr:tstr-infinite-faithful
$x_0, x_1, x_2, \ldots$, $X$'in farklı elemanları olsun; $X$ sonsuz olduğu için bunlar vardır. Her $i$ için $f(x_i) = x_{i+1}$ ve diğer elemanlar için $f(x) = x$ olsun. O zaman $f^m(x_0) = x_m$ ve $f^n(x_0) = x_n$ olur ve $m \ne n$ için $x_m \ne x_n$'dir. Yani $f \mapsto f^m$ ve $f \mapsto f^n$ değerleri $f$'de farklıdır.

$N$ tipinden iki kapalı terim βη-eşitse, @thm:tstr-set-model gereğince her $X$ üzerinde aynı değere sahiptir. Karşıtı için, @lem:stlc-closed-normal gereğince $N$ tipinden her kapalı terim bir $\overline{n}$ sayı terimine ya da $\lambda f{:}o \to o.f$ terimine β-eşittir ve sonuncusu $\overline{1}$ teriminin η-indirgenmiş hâlidir. Yani her terim bir sayı terimine βη-eşittir. İki terim, $m < n$ olmak üzere $\overline{m}$ ve $\overline{n}$'ye βη-eşit olsun. $k = m + 2$ elemanlı bir küme üzerinde $m < k - 1$ olur, dolayısıyla @prop:tstr-finite-model gereğince iki değer farklıdır. Yani her sonlu $X$ üzerinde aynı değere sahip terimler βη-eşittir.
:::

::: solution exr:tstr-werner1997
$x \approx y$'yi $x$ üzerinde özyinelemeyle, onun içinde de $y$ üzerinde özyinelemeyle tanımlayın: $x = \mathrm{sup}\,A\,f$ ve $y = \mathrm{sup}\,B\,g$ için,
$$ x \approx y \;:=\; (\forall a{:}A.\ \exists b{:}B.\ f\,a \approx g\,b) \wedge (\forall b{:}B.\ \exists a{:}A.\ f\,a \approx g\,b) , \qquad z \in \mathrm{sup}\,B\,g \;:=\; \exists b{:}B.\ z \approx g\,b . $$
Yansıma, $x$ üzerinde tümevarımla: her $a$ için $b = a$ alın ve $f\,a \approx f\,a$, tümevarım hipoteziyle gelir. Simetri, bütün $y$ için $x$ üzerinde tümevarımla: $x$ ile $y$'nin yeri değişince tanımın iki parçası yer değiştirir ve tümevarım hipotezi $f\,a \approx g\,b$'yi $g\,b \approx f\,a$'ya çevirir. Geçişkenlik, bütün $y$ ve $z$ için $x$ üzerinde tümevarımla: $x \approx y$, $y \approx z$ ve $z = \mathrm{sup}\,C\,h$ olsun. $a : A$ için $f\,a \approx g\,b$ olan bir $b$ ve sonra $g\,b \approx h\,c$ olan bir $c$ vardır, dolayısıyla $f\,a$ üzerindeki tümevarım hipoteziyle $f\,a \approx h\,c$ olur. Diğer parça da aynıdır. Geçişkenlik ve simetri ile $z \approx z'$ ve $z \in y$ için $z' \in y$ çıkar.

Genişleme: bütün $z$ için $z \in x \leftrightarrow z \in y$ olsun ve $x = \mathrm{sup}\,A\,f$, $y = \mathrm{sup}\,B\,g$ olsun. $a : A$ için yansımayla $f\,a \in x$ olur, dolayısıyla $f\,a \in y$ olur ve bu, $f\,a \approx g\,b$ olan bir $b$ verir. Diğer parça da aynıdır, yani $x \approx y$. Boş küme $\mathrm{sup}\,\bot\,e$'dir; $e$ boş tipten giden fonksiyondur ve $z \in \mathrm{sup}\,\bot\,e$, $\bot$'un bir elemanını ister, bu yüzden hiç sağlanmaz. Çift aksiyomu için $x$ ve $y$ verilince, $g\,\mathrm{true} = x$ ve $g\,\mathrm{false} = y$ olmak üzere $p = \mathrm{sup}\,\mathrm{Bool}\,g$ olsun. O zaman $z \in p$, ancak ve ancak $z \approx x$ ya da $z \approx y$ ise sağlanır.
:::

::: solution exr:tstr-aczel1978
$x = \mathrm{sup}\,A\,f$ için ardıl $s(x)$'i, $f'\,(\mathrm{inl}\,a) = f\,a$ ve $f'\,(\mathrm{inr}\,\ast) = x$ olmak üzere $\mathrm{sup}\,(A + 1)\,f'$ olarak tanımlayın. Elemanları $x$'in elemanları ve $x$'in kendisidir, yani $s(x) = x \cup \{x\}$. Eşit kümelerin ardılları eşittir: $y = \mathrm{sup}\,B\,g$ olmak üzere $x \approx y$ ise $s(x)$'in her $\mathrm{inl}\,a$ dalı, $x \approx y$ gereğince $s(y)$'nin bir $\mathrm{inl}\,b$ dalıyla eşleşir ve $\mathrm{inr}\,\ast$ dalı, $x \approx y$ olduğu için $\mathrm{inr}\,\ast$ ile eşleşir. Diğer yön de aynıdır. Sonra $\mathrm{en}\,0 = \mathrm{sup}\,\bot\,e$ ve $\mathrm{en}\,(n + 1) = s(\mathrm{en}\,n)$ olur; bu, `Nat` özyineleyicisinin $V$ içine uygulanmasıyla elde edilir.

$\emptyset \in \omega$ için $0$ dalını alın: yansımayla $\emptyset \approx \mathrm{en}\,0$. $x \in \omega$ olsun, yani bir $n$ için $x \approx \mathrm{en}\,n$ olsun. O zaman $s(x) \approx s(\mathrm{en}\,n) = \mathrm{en}\,(n + 1)$, dolayısıyla $n + 1$ dalıyla $s(x) \in \omega$ olur.

İspat, $\omega$ tanımında $\mathrm{Nat} : U$ olduğunu kullanır, çünkü $\mathrm{sup}$, dal tipi olarak $U$'nun bir tipini alır. Ayrıca boş küme için $\bot : U$ olduğunu ve ardıl için $U$'nun $A + 1$ altında kapalı olduğunu kullanır.
:::
