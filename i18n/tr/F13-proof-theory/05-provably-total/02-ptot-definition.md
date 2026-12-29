---
title: İspatlanabilir biçimde tam
source: content/F13-proof-theory/05-provably-total/02-ptot-definition.md
source_hash: "ab294502"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir aritmetik teorisi fonksiyonlardan söz etmez. Sayılardan söz eder ve bir sayı bir programın kodu olabilir. Bu yüzden “$f$ fonksiyonu tamdır” cümlesi, $f$ için bir program hakkında bir cümleye dönüşmelidir. Bu kısım bu cümleyi kurar, sonra da programın seçimine ne kadar çok şeyin bağlı olduğunu gösterir.

## Bir program hakkında bir cümle

$e$, bir girdili bir yazmaç programının (@def:rgm-program) kodu olsun. F5'teki Kleene T yüklemi, bir $s$ sayısının, $e$ programının $x$ girdisi üzerindeki çalışmasının tümünü, başlangıçtan ilk durma konfigürasyonuna kadar kodladığını söyler. Bu ciltte $T$ bir teorinin harfidir, bu yüzden şöyle yazarız:
$$ \mathrm{Run}(e, x, s) \quad \text{ile gösterdiğimiz yüklem: } T_1(e, x, s) \text{, @def:murec-t-predicate tanımındaki.} $$
$U(s)$, çalışmanın sonunda duran çıktıdır. İkisi de ilkel özyinelemelidir (@thm:murec-normal-form). Demek ki @lem:hilp-indicator gereğince $\mathrm{Run}$, $\mathsf{PRA}$'nın niceleyicisiz bir formülüdür ve $U$ bir fonksiyon sembolüdür.
$$ \mathrm{Tot}(e) \; = \; \forall x \, \exists s \; \mathrm{Run}(e, x, s) $$ {#eq:ptot-tot}
cümlesi, $e$ programının her girdide durduğunu söyler.

::: definition def:ptot-provably-total (İspatlanabilir biçimde tam fonksiyon) {lean="none: Mathlib has no theory PRA"}
$T$, $\mathsf{PRA}$'yı içeren bir teori olsun (@def:hilp-contains-pra). Bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonuna, aşağıdaki iki koşulu sağlayan bir $e$ programı varsa $T$'nin **ispatlanabilir biçimde tam fonksiyon**u (provably total function) ya da $T$ içinde *ispatlanabilir biçimde tam* denir. Bu, her girdide tanımlı olduğu $T$ teorisinde ispatlanabilen bir fonksiyon demektir.

1. $e$, $f$'yi hesaplar: her $x$ girdisinde $f(x)$ çıktısıyla durur;
2. $T \vdash \mathrm{Tot}(\bar{e})$; burada $\mathsf{PRA}$'nın bir formülü, $T$'ye çevirisinin yerine geçer.
:::

İki maddenin niteliği farklıdır. Madde 1 makine hakkında bir olgudur. $T$ ne derse desin, geçerlidir ya da değildir. Madde 2, $T$ içindeki ispatlar hakkında bir olgudur. İki özelliği de olan bir programa $f$ için *ispatlanabilir biçimde tam program* denir. $k$ argümanlı bir fonksiyon için aynı biçimde $T_k$'yi kullanın ya da argümanları bir sayıya kodlayın.

::: pitfall pit:ptot-program (Fonksiyon mu, program mı?)
“$\mathsf{PA}$, $f$'nin tam olduğunu ispatlamaz” sözü iki anlama gelebilir. Akıldaki $e$ programı için $\mathsf{PA}$'da $\mathrm{Tot}(\bar{e})$ cümlesinin bir ispatının olmadığı anlamına gelebilir. O zaman aynı $f$ için başka bir programın yine de bir ispatı olabilir. Ya da $f$ için hiçbir programın bir ispatının olmadığı anlamına gelebilir. $f$'nin ispatlanabilir biçimde tam olmadığını yalnızca ikincisi söyler. Her iki türden ifadeler de ispatlayacağız, bu yüzden her seferinde neyin iddia edildiğine bakın.
:::

## Arayan programlar

Bu bölümün programlarının çoğu aynı şeyi yapar. Bir $R(x, y)$ koşulu sağlanana kadar $y = 0, 1, 2, \dots$ değerlerine bakar, sonra bir değer yazdırırlar. $\mathsf{PRA}$ böyle bir program hakkında ne bilir?

::: lemma lem:ptot-search (Arama programları) {lean="none: Mathlib has no theory PRA"}
$R(x, y)$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü, $u(x, y)$ de bir fonksiyon sembolü olsun. Öyle bir $e$ programı ve öyle bir $r$ fonksiyon sembolü vardır ki $\mathsf{PRA}$ şunları ispatlar:

1. $R(x, y) \rightarrow \mathrm{Run}(\bar{e}, x, r(x, y))$;
2. $\mathrm{Run}(\bar{e}, x, s) \rightarrow \exists y \le s \, \bigl( R(x, y) \wedge U(s) = u(x, y) \bigr)$.

Demek ki $\mathsf{PRA} \vdash \exists s \, \mathrm{Run}(\bar{e}, x, s) \leftrightarrow \exists y \, R(x, y)$.
:::

::: proof
*Bir fonksiyon sembolü.* Önce her $f$ fonksiyon sembolü için öyle bir $P_f$ programı ve öyle bir $r_f$ fonksiyon sembolü olduğunu gösteririz ki $\mathsf{PRA}$ şunu ispatlar:
$$ \mathrm{Run}(\bar{P}_f, x, r_f(x)) \wedge U(r_f(x)) = f(x) . $$
$f$'nin tanımını izleriz. Bir başlangıç fonksiyonu için programın komut sayısı sabittir. Bu programın bütün döngüleri yalnızca bir yazmacı kopyalar. Bir bileşke için parçaların programlarını birbiri ardına çalıştırın. Çalışmanın tümünün kodu, parçaların kodlarından hesaplanır. Bir özyineleme için programın bir döngüsü vardır ve $y$ numaralı turda $h(x, y)$'den $h(x, y + 1)$'i hesaplar. $y$ numaralı tura kadarki çalışmanın kodu, $y$ üzerinde ilkel özyinelemeyle tanımlanır. Her durumda $\mathsf{PRA}$, her konfigürasyonun bir öncekinden doğru komutla elde edildiğini kontrol etmelidir. Bu, niceleyicisiz bir formül için, çalışmadaki yer üzerinde bir tümevarımdır.

*Arama.* $e$ programının bir $y$ sayacı vardır. $y = 0$ ile başlar ve @lem:hilp-indicator lemmasındaki $\chi_R$ fonksiyonunun programını çalıştırır. Çıktı 0 ise sayaca 1 ekler ve bunu tekrarlar. Çıktı 1 ise $u$'nun programını $x, y$ üzerinde çalıştırır ve durur.

1. $R(x, y)$ sağlansın. $R(x, y_0)$ koşulunu sağlayan en küçük $y_0 \le y$, $x$ ve $y$'nin ilkel özyinelemeli bir fonksiyonudur. $e$'nin çalışması $y_0 + 1$ testten ve $u$ için bir çalışmadan oluşur, bu yüzden onun $r(x, y)$ kodu da ilkel özyinelemelidir.
2. Bir programın verilen bir girdiden yalnızca bir çalışması vardır: $s$ ve $s'$ iki çalışmayı kodluyorsa, $i$ numaralı yerdeki elemanları, $i$ üzerinde tümevarımla, eşittir. $\mathrm{Run}(\bar{e}, x, s)$ sağlansın. Çalışma biter, demek ki $u$'nun programına ulaşmıştır. $y$, sayacın bu andaki içeriği olsun. Bundan önceki testin çıktısı 1'di. İspatın ilk kısmı ve teklik gereğince bu $R(x, y)$'yi, aynı biçimde de $U(s) = u(x, y)$'yi verir. $y$ sayısı, $s$'nin kodladığı bir konfigürasyonda geçer, bu yüzden $y \le s$.
:::

$R(x, y)$ olarak $y = y$ formülünü, $u$ olarak da $u(x, y) = f(x)$ olan bir fonksiyon sembolü alın. O zaman arama $y = 0$'da durur ve $\mathsf{PRA}$, $e$'nin tam olduğunu ispatlar. Demek ki *her ilkel özyinelemeli fonksiyon $\mathsf{PRA}$ içinde* ve $\mathsf{PRA}$'yı içeren her teoride *ispatlanabilir biçimde tamdır*.

Lemmanın ikinci bir kullanımı vardır. $T$'nin $\forall x \, \exists y \, R(x, y)$ cümlesini ispatladığını varsayalım. O zaman $R(x, y)$'yi sağlayan en küçük $y$'yi arayan program $T$ içinde ispatlanabilir biçimde tamdır. Demek ki $f$'nin ispatlanabilir biçimde tam olduğunu göstermek için makineleri unutabiliriz. Bize, $f(x)$'in $R(x, y)$'yi sağlayan ilk $y$'den okunabildiği niceleyicisiz bir $R(x, y)$ koşulu ve böyle bir $y$'nin var olduğunun $T$ içinde bir ispatı gerekir.

::: example ex:ptot-three-programs (Bir çelişki arayan üç program)
$\mathrm{Contr}(p)$, $\mathrm{Prf}_{\mathsf{PA}}(p, \ulcorner 0 = 1 \urcorner)$ formülü olsun. $p$'nin, $0 = 1$'in $\mathsf{PA}$ içindeki bir ispatını kodladığını söyler ve bir program bunu test edebilir.

- *A programı* bütün $p \le x$ sayılarını test eder, sonra 0 yazdırır. $\mathsf{PRA}$ içinde ispatlanabilir biçimde tamdır. Testler zaman alır ama çıktıyı değiştirmez.
- *B programı* bekler. $p = 0, 1, 2, \dots$ sayılarını test eder ve $\mathrm{Contr}(p)$'yi sağlayan bir $p$ bulunca 0 yazdırır. $\mathsf{PA}$ tutarlıysa hiçbir girdide durmaz. Demek ki hiçbir tam fonksiyonu hesaplamaz.
- *C programı* bütün $p \le x$ sayılarını test eder. $\mathrm{Contr}(p)$'yi sağlayan hiçbir $p$ bulmazsa 0 yazdırır. Bir tane bulursa sonsuza kadar çalışır.

$\mathsf{PA}$ tutarlıysa C programı, A programı gibi, her yerde 0 olan fonksiyonu hesaplar. $\mathsf{PA}$, C'nin her girdide durduğunu ispatlar mı? C'nin $x$ için durduğundan emin olmak için, hiçbir $p \le x$ sayısının $0 = 1$'in bir ispatı olmadığını bilmek gerekir. Bütün $x$'ler için birlikte bu, $\mathrm{Con}_{\mathsf{PA}}$'dır.
:::

## Aynı fonksiyon, başka bir program

C programının yöntemi her fonksiyon ve her teori için işler.

::: proposition prop:ptot-other-program (Teorinin güvenmediği bir program) {lean="none: Mathlib has no arithmetization of proofs"}
$T$, $\mathsf{PRA}$'yı içeren, aksiyomlarının kümesi h.s. olan tutarlı bir teori olsun. Her hesaplanabilir tam $f$ fonksiyonu için, $f$'yi hesaplayan öyle bir $e'$ programı vardır ki $T$, $\mathrm{Tot}(\bar{e}')$ cümlesini ispatlamaz.
:::

::: proof
$e$, $f$ için bir program olsun, $\mathrm{Contr}_T(p)$ de $\mathsf{PRA}$'nın “$p$, $T$ içinde bir çelişkinin ispatını kodlar” diyen formülü olsun. Bu formül, @thm:hilp-second teoremindeki gibi, aksiyomların ilkel özyinelemeli bir listesinden kurulur. Şöyle tanımlayalım:
$$ R(x, s) \; = \; \mathrm{Run}(\bar{e}, x, s) \wedge \neg \exists p \le x \; \mathrm{Contr}_T(p) . $$
İlkel özyinelemeli bir koşul üzerindeki sınırlı bir niceleyici, ilkel özyinelemeli bir koşul verir. Demek ki bu, $\mathsf{PRA}$ için niceleyicisiz bir formüldür. $e'$, $R$ ve $u(x, s) = U(s)$ için @lem:ptot-search lemmasının programı olsun.

$T$ tutarlıdır, bu yüzden $\mathrm{Contr}_T(p)$ her $p$ için yanlıştır. Dolayısıyla ancak ve ancak $\mathrm{Run}(e, x, s)$ doğruysa $R(x, s)$ doğrudur ve $e'$ programı $f$'yi hesaplar.

$T$'nin $\mathrm{Tot}(\bar{e}')$ cümlesini ispatladığını varsayalım. Lemmanın 2. maddesi gereğince $T$, $\forall x \, \exists s \, R(x, s)$ cümlesini ispatlar. O hâlde $T$, $\forall x \, \neg \exists p \le x \, \mathrm{Contr}_T(p)$ cümlesini ispatlar ve $x = p$ ile bu, $\forall p \, \neg \mathrm{Contr}_T(p)$ verir. Bu $\mathrm{Con}_T$'dir ve @thm:hilp-second gereğince $T$ onu ispatlamaz.
:::

Demek ki “ispatlanabilir biçimde tam”, bir fonksiyonun en iyi programından aldığı bir özelliktir. Bir programa bakıp $T$'nin onda başarısız olduğunu görmek yetmez.

## Hiçbir programın kurtaramadığı bir fonksiyon

$T$'nin bütün programlarında başarısız olduğu bir hesaplanabilir tam fonksiyon var mıdır? Teori programlar hakkında doğruyu söylüyorsa, böyle bir fonksiyon vardır ve onu bir köşegen üzerinde buluruz.

::: theorem thm:ptot-diagonal (İspatlanabilir biçimde tam olmayan bir tam fonksiyon) {lean="none: Mathlib has no theory PRA"}
$T$, $\mathsf{PRA}$'yı içeren, aksiyomlarının kümesi h.s. olan bir teori olsun. $T \vdash \mathrm{Tot}(\bar{e})$ olan her $e$ programı için $\mathrm{Tot}(\bar{e})$ cümlesinin doğru olduğunu varsayalım. O zaman $T$ içinde ispatlanabilir biçimde tam olmayan bir hesaplanabilir tam fonksiyon vardır.
:::

::: proof
Aksiyomlar h.s. olduğundan $T$'nin teoremleri de h.s.'dir. Demek ki $T \vdash \mathrm{Tot}(\bar{e})$ olan bütün $e$'lerin kümesi h.s.'dir. 0 fonksiyonunun bir programını içerdiği için de boş değildir. Dolayısıyla tam olarak bu programların hesaplanabilir bir $e_0, e_1, e_2, \dots$ listesi vardır. Şöyle tanımlayalım:
$$ d(n) \; = \; \text{şu programın çıktısı: } e_n \text{, girdi: } n , \text{ artı } 1 . $$ {#eq:ptot-diagonal}
$d$ fonksiyonu hesaplanabilirdir: $e_n$'yi hesaplayın, onu $n$ üzerinde çalıştırın ve 1 ekleyin. Tamdır, çünkü varsayım gereğince her $e_n$ her girdide durur.

$d$'nin $T$ içinde ispatlanabilir biçimde tam olduğunu varsayalım. O zaman $T \vdash \mathrm{Tot}(\bar{e})$ olan bir $e$ programı vardır. Bu program listededir, $e = e_n$ olsun. $n$ girdisinde çıktısı $d(n)$'dir, @eq:ptot-diagonal gereğince de çıktısı $d(n) - 1$'dir. Bu bir çelişkidir.
:::

@fig:ptot-diagonal argümanı gösterir.

::: figure fig:ptot-diagonal {fig=f13-ptot-diagonal width=0.9}
$T$'nin tam olduğunu ispatladığı her program için bir satırı olan bir tablo; burada ilk satırlarda $0$, $n + 1$, $2n$, $n^2$ ve $2^n$ için programlar vardır. $d$ fonksiyonu köşegendeki sayıları alır ve 1 ekler. Demek ki $n$ numaralı satırdan $n$ argümanında farklıdır.
:::

$T = \mathsf{PA}$ için varsayım geçerlidir, çünkü $\mathsf{PA}$'nın bütün aksiyomları $\mathbb{N}$ içinde doğrudur, bütün teoremleri de öyledir. Biz bundan daha azını kullandık: yalnızca $\mathrm{Tot}(\bar{e})$ biçimindeki teoremlerin doğru olması gerekir. Ama bu kadarı gereklidir.

::: example ex:ptot-unsound (Gereğinden fazlasını ispatlayan bir teori)
$T$, $\mathsf{PA}$ ile $\neg \mathrm{Con}_{\mathsf{PA}}$ aksiyomundan oluşsun. $\mathsf{PA}$ tutarlıysa $T$ de @thm:hilp-second gereğince tutarlıdır. Yeni aksiyomu yanlıştır. $T$, @ex:ptot-three-programs içindeki B programının her girdide durduğunu ispatlar ve bu da yanlıştır.

Şimdi $f$, programı $e$ olan *herhangi* bir hesaplanabilir tam fonksiyon olsun. Aşağıdaki program aynı anda iki şey yapar: $e$'yi $x$ üzerinde çalıştırır ve $\mathrm{Contr}(p)$'yi sağlayan bir $p$ arar. Çalışma biter bitmez $e$'nin çıktısını yazdırır. Bir $p$ bulur bulmaz 0 yazdırır. Hiçbir $p$ yoktur, demek ki program $f$'yi hesaplar. Ama $T$ bir $p$ olduğuna inanır ve bu yüzden programın her girdide durduğunu ispatlar. Dolayısıyla bütün hesaplanabilir tam fonksiyonlar $T$ içinde ispatlanabilir biçimde tamdır. Bu teori tutarlı olduğu ve aksiyomlarının kümesi h.s. olduğu hâlde @thm:ptot-diagonal teoreminin sonucu onun için yanlıştır.
:::

Teoremin $d$ köşegen fonksiyonu, $T$'nin ispatlarını listelediğimiz sıraya bağlıdır. $\mathsf{PA}$'nın ispatlayabildikleri ile ispatlayamadıkları arasındaki sınır hakkında bize hiçbir şey söylemez. Bölümün geri kalanı bu sınırı, kısa bir tanımı olan fonksiyonlarla çizer.

::: check chk:ptot-definition

1. $T = \mathsf{PA}$ ise @def:ptot-provably-total tanımının hangi maddesi @ex:ptot-three-programs içindeki B programı için, hangi maddesi C programı için sağlanmaz?
2. $e$, her girdide duran bir program olsun. $\mathsf{PRA}$ neden her $n$ sayısı için $\exists s \, \mathrm{Run}(\bar{e}, \bar{n}, s)$ cümlesini ispatlar? Bu neden $\mathrm{Tot}(\bar{e})$'yi vermez?
3. @thm:ptot-diagonal teoreminin ispatı, $T$'nin aksiyomlarının kümesinin h.s. olduğunu nerede kullanır?
4. @eq:ptot-diagonal eşitliğindeki $d$ fonksiyonu tam ve hesaplanabilirdir ve “$e_n$'yi hesaplayın, $n$ üzerinde çalıştırın, 1 ekleyin” onun için bir programdır. Bu program neden listede değildir?
:::
