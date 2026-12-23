---
title: "Singleton sınırı"
source: content/D5-coding-theory/04-bounds/02-cbd-singleton.md
source_hash: "d611d3b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci sınır, her kelimenin bir parçası silindikten sonra kod kelimelerini karşılaştırır. Her alfabe için geçerlidir.

::: theorem thm:cbd-singleton (Singleton sınırı)
$1 \le d \le n$ ve $q \ge 2$ için
$$ A_q(n, d) \le q^{n - d + 1} . $$ {#eq:cbd-singleton}
Demek ki $k \ge 1$ olan her $[n, k, d]_q$ kodu için $k + d \le n + 1$'dir. Buna **Singleton sınırı** (Singleton bound) denir.
:::

::: proof
$C$, uzunluğu $n$ olan ve herhangi iki kelimesinin uzaklığı en az $d$ olan bir kod olsun. Her kod kelimesinin son $d - 1$ koordinatını silin (@fig:cbd-singleton). Farklı iki kod kelimesi eşit hâle gelseydi, yalnızca silinen $d - 1$ koordinatta farklı olurlardı ve uzaklıkları $d$'den küçük olurdu. Demek ki kısalan kelimeler, uzunluğu $n - d + 1$ olan birbirinden farklı kelimelerdir ve bunlardan en çok $q^{n - d + 1}$ tane vardır. Doğrusal bir kodun $q^k$ kelimesi vardır, dolayısıyla $k \le n - d + 1$.
:::

::: lean thm:cbd-singleton
:::

::: figure fig:cbd-singleton {fig=d5-cbd-singleton width=1}
Bir $[4, 2, 3]_3$ kodu olan tetrakodun dokuz kelimesi, sütunlar hâlinde. $d - 1 = 2$ koordinatı sildikten sonra kelimeler hâlâ birbirinden farklıdır. Burada $\mathbb{F}_3$ üzerindeki her ikili bir kez görünür, dolayısıyla kod sınıra ulaşır.
:::

A1'in Hamming kodu için $k + d = 4 + 3 = 7$'dir ve sınır 8'e izin verir. İkili kodlar için sınır zayıftır. $A_2(10, 5) \le 64$ verir, gerçek değer ise 12'dir [@best1978].

## Sınıra ulaşan kodlar

::: definition def:cbd-mds (MDS kodu)
$M = q^{n - d + 1}$ olan bir $(n, M, d)_q$ koduna **en büyük uzaklıklı ayrılabilir kod** (maximum distance separable code) ya da MDS kodu denir. $k \ge 1$ olan doğrusal bir $[n, k, d]_q$ kodu, ancak ve ancak $d = n - k + 1$ ise bir MDS kodudur.
:::

::: lean def:cbd-mds
:::

$d = 1$ ile bütün $\mathbb{F}_q^n$ uzayı bir MDS kodudur. $[n, 1, n]_q$ tekrar kodu da öyledir. $n \ge 2$ için koordinatlarının toplamı 0 olan kelimeler bir $[n, n - 1, 2]_q$ MDS kodu oluşturur. Bu üç aile her $q$ için vardır ve onlara aşikâr MDS kodları deriz. Tetrakod başka bir örnektir. Bölüm 7'de Reed-Solomon kodları, her boyut için, uzunluğu $q$'ya kadar olan MDS kodları verir.

::: proposition prop:cbd-mds-columns (MDS kodları ve sütunlar) {lean="none: the four conditions on columns, information sets and the check matrix need a long chain of equivalences"}
$C$, $1 \le k \le n$ olan bir $[n, k]_q$ kodu ve $G$ onun bir üreteç matrisi olsun. Aşağıdakiler denktir.

1. $C$ bir MDS kodudur.
2. $G$'nin herhangi $k$ sütunu doğrusal bağımsızdır.
3. $k$ konumdan oluşan her küme $C$'nin bir bilgi kümesidir.

$k \le n - 1$ ise ve $H$, $C$'nin bir denetim matrisiyse, bunlar aşağıdaki ifadeye de denktir.

4. $H$'nin herhangi $n - k$ sütunu doğrusal bağımsızdır.
:::

::: proof
$S$, $k$ konumdan oluşan bir küme ve $G_S$, $G$'nin $S$'deki sütunlarının $k \times k$ matrisi olsun. $mG$ kod kelimesinin $S$ üzerindeki harfleri $m G_S$'dir. $S$'deki sütunlar ancak ve ancak $G_S$ tersinirse bağımsızdır ve bu, bir bilgi kümesinin tanımıdır. Demek ki 2 ve 3 denktir.

Singleton sınırı gereğince $C$, ancak ve ancak $d \ge n - k + 1$ ise bir MDS kodudur. Bu, sıfırdan farklı hiçbir kod kelimesinin $k$ ya da daha çok sıfırı olmadığı anlamına gelir. Demek ki $C$, ancak ve ancak $k$ konumluk her $S$ kümesi için $m G_S = 0$ yalnızca $m = 0$ iken sağlanıyorsa bir MDS kodudur. Bu, her $G_S$'nin tersinir olduğunu söyler, dolayısıyla 1 ve 2 denktir.

@thm:lcod-columns gereğince $d$, $H$'nin bağımlı sütunlarının en küçük sayısıdır. Demek ki ancak ve ancak $H$'nin herhangi $n - k$ sütunu bağımsızsa $d \ge n - k + 1$'dir ve 1 ile 4 denktir.
:::

Demek ki bir MDS kodunun bir kod kelimesinin herhangi $k$ sembolü öteki $n - k$ sembolü belirler. Hangi konumlarda olursa olsun $n - k$ sembol silinirse onları yeniden hesaplayabiliriz. Depolama sistemleri bu özelliği kullanır.

::: proposition prop:cbd-mds-dual (Bir MDS kodunun duali) {lean="none: rests on prop:cbd-mds-columns"}
$1 \le k \le n - 1$ olsun. Bir $[n, k]_q$ kodu $C$, ancak ve ancak $C^{\perp}$ bir MDS koduysa bir MDS kodudur.
:::

::: proof
Dual bir $[n, n - k]_q$ kodudur ve $1 \le n - k \le n - 1$'dir. $C$'nin bir $H$ denetim matrisi $C^{\perp}$'in bir üreteç matrisidir. @prop:cbd-mds-columns önermesinin 4. ifadesi gereğince $C$, ancak ve ancak $H$'nin herhangi $n - k$ sütunu bağımsızsa bir MDS kodudur. Boyutu $n - k$ olan $C^{\perp}$ kodu için 2. ifade gereğince, aynı koşul $C^{\perp}$'in bir MDS kodu olduğunu söyler.
:::

$k$ üzerindeki koşul gereklidir, çünkü $k = n$ için dual $\{0\}$'dır ve onun en küçük uzaklığı yoktur.

::: proposition prop:cbd-binary-mds (İkili MDS kodları) {lean="none: rests on thm:lcod-systematic"}
$n \ge 1$ olsun. Uzunluğu $n$ olan ikili doğrusal MDS kodları, $[n, 1, n]$ tekrar kodu, bütün $[n, n, 1]$ uzayı ve $n \ge 2$ için $[n, n - 1, 2]$ çift ağırlık kodudur.
:::

::: proof
Bu kodların MDS kodu olduğunu gördük. $n = 1$ için $k \ge 1$ olan kod yalnızca $\mathbb{F}_2$'dir ve bu, hem tekrar kodu hem bütün uzaydır. $n \ge 2$ olsun ve $C$, boyutu $k$ olan bir MDS kodu olsun.

$k = 1$ ise sıfırdan farklı kod kelimesinin ağırlığı $d = n$'dir, dolayısıyla $C$ tekrar kodudur. $k = n$ ise $C = \mathbb{F}_2^n$'dir. $2 \le k \le n - 1$ olsun. İlk $k$ konum bir bilgi kümesidir, dolayısıyla $C$'nin bir $[\, I_k \mid A \,]$ üreteç matrisi vardır. Her satırın ağırlığı en az $d = n - k + 1$'dir. İlk $k$ konumda bir tek 1'i vardır, dolayısıyla $A$'daki $n - k$ elemanının hepsi 1'dir. İlk iki satırın toplamı, ağırlığı 2 olan sıfırdan farklı bir kod kelimesidir. Demek ki $n - k + 1 \le 2$'dir ve bu yalnızca $k = n - 1$'i bırakır. O zaman $A$ birlerden oluşan bir sütundur, her satırın ağırlığı 2'dir ve $C$ çift ağırlık kodunun içindedir. İkisinin de boyutu $n - 1$'dir, dolayısıyla eşittirler.
:::

$n = 2$ için tekrar kodu ile çift ağırlık kodu aynı $\{00, 11\}$ kodudur.

## Bir MDS kodu ne kadar uzun olabilir?

Sabit bir $q$ ve $k$ için bir MDS kodunun uzunluğu sınırlıdır. MDS sanısı, B. Segre'nin 1955'teki bir sorusuna dayanır. Sanı, $2 \le k \le q$ olmak üzere $\mathbb{F}_q$ üzerindeki doğrusal bir MDS kodunun uzunluğunun, $q$'nun çift sayı ve $k = 3$ ya da $k = q - 1$ olduğu durum dışında, en çok $q + 1$ olduğunu söyler. İstisnai durumlarda uzunluk en çok $q + 2$'dir. $k = 1$ için, tekrar kodları yüzünden, bir sınır yoktur. Sanının büyük bir parçası S. Ball'un bir teoremidir.

::: proposition prop:cbd-ball-mds (Ball teoremi, ispatsız) {lean="none: the theorem of Ball on MDS codes is not in Mathlib; the proof is long"}
$p$ asal ve $h \ge 1$ olmak üzere $q = p^h$ ve $2 \le k \le p$ olsun. $\mathbb{F}_q$ üzerinde boyutu $k$ olan her doğrusal MDS kodunun uzunluğu en çok $q + 1$'dir.
:::

$q = p$ için bu, $2 \le k \le q$ olan bütün $k$'leri kapsar, dolayısıyla sanı asal cisimler üzerinde doğrudur [@ball2012]. İspat bu cildin yöntemlerinin dışındadır. Notlar öteki cisimler hakkında daha çok şey söyler.

::: check chk:cbd-singleton
1. Singleton sınırının $n = 10$ ve $d = 4$ için izin verdiği en büyük $k$ nedir? Bir ikili doğrusal kod ona ulaşır mı?
2. $\mathbb{F}_5$ üzerinde parametreleri $[4, 2, 3]$ olan bir MDS kodunu, üreteç matrisiyle bulun.
3. $C$, $2 \le k \le n - 2$ olan bir ikili $[n, k]$ kodu olsun. $k$ konumdan oluşan kümelerin en az biri neden bilgi kümesi değildir?
:::
