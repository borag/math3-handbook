---
title: Bu mertebede basit grup yoktur
source: content/A3-groups/05-sylow/05-syl-not-simple.md
source_hash: "294131ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\{e\}$'den farklı bir grubun normal alt grupları yalnızca $\{e\}$ ve grubun kendisiyse bu grup basittir. Bölüm 6 basit grupları inceler ve $A_5$'in basit olduğunu ispatlar. Burada Sylow teoremlerini kullanarak birçok mertebede basit grup olmadığını göstereceğiz. Yöntem saymaktır. $|G|$'yi bölen bir $p$ asalı için $n_p = 1$ ise Sylow $p$-alt grubu @cor:syl-normal-iff-unique gereğince normaldir. $|G|$, $p$'nin kuvveti olmadıkça bu alt grup ne $\{e\}$ ne de $G$'dir.

Asal kuvvet mertebeli gruplar zaten çözülmüştür. Mertebesi $p$ olan bir grup devirli ve basittir. $k \geq 2$ olmak üzere mertebesi $p^k$ olan bir $G$ grubu basit değildir: merkezi $\{e\}$ değildir (@prop:act-p-group-center) ve normaldir. Merkez $G$'nin tamamıysa $G$ değişmelidir. Cauchy teoremine göre mertebesi $p$ olan bir alt grup vardır; bu alt grup normaldir ve ne $\{e\}$ ne de $G$'dir.

## pq mertebeli gruplar

::: proposition prop:syl-order-pq-cyclic (pq mertebeli gruplar)
$p < q$ asal sayılar olsun ve $p \nmid q - 1$ olsun. Mertebesi $pq$ olan her grup devirlidir.
:::

::: proof
@thm:syl-third gereğince $n_q$, $p$'yi böler ve $n_q \equiv 1 \pmod q$ olur. $1 < p < q + 1$ olduğundan $p$ sayısı $q$ modülünde 1'e denk değildir, yani $n_q = 1$ olur. Aynı biçimde $n_p$, $q$'yu böler ve hipotez gereğince $q \not\equiv 1 \pmod p$ olduğundan $n_p = 1$ olur. Mertebeleri $p$ ve $q$ olan Sylow alt grupları $P = \langle x \rangle$ ve $Q = \langle y \rangle$ olsun. İkisi de normaldir. Kesişimleri ikisinin de alt grubudur, bu yüzden mertebesi hem $p$'yi hem $q$'yu böler ve $P \cap Q = \{e\}$ olur.

$c = xyx^{-1}y^{-1}$ elemanı $Q$'dadır, çünkü $c = (xyx^{-1}) y^{-1}$ ve $Q$ normaldir. $P$'dedir de, çünkü $c = x (yx^{-1}y^{-1})$ ve $P$ normaldir. Demek ki $c = e$ ve $xy = yx$ olur. O zaman her $j$ için $(xy)^j = x^j y^j$ olur. $xy$'nin mertebesi $pq$'yu böler. $(xy)^p = e$ olsaydı $y^p = x^{-p} = e$ olurdu, yani $q$, $p$'yi bölerdi; bu yanlıştır. $(xy)^q = e$ olsaydı $x^q = y^{-q} = e$ olurdu, yani $p$, $q$'yu bölerdi; bu yanlıştır. Ayrıca $x \notin Q$ olduğundan $xy \neq e$ olur. Böylece $xy$'nin mertebesi $pq$'dur ve $G = \langle xy \rangle$ olur.
:::

::: lean prop:syl-order-pq-cyclic
:::

Dolayısıyla mertebesi $15 = 3 \cdot 5$, $33 = 3 \cdot 11$ ya da $35 = 5 \cdot 7$ olan her grup devirlidir. $p \nmid q - 1$ koşulu gereklidir. $6 = 2 \cdot 3$ için $2 \mid 2$ olur ve $S_3$ devirli değildir. $21 = 3 \cdot 7$ için $3 \mid 6$ olur ve Bölüm 7, mertebesi 21 olan değişmeli olmayan bir grup kurar. $p < q$ olan $pq$ mertebeli her grupta ispatın ilk adımı yine işler: $n_q = 1$ olur, yani grup basit değildir.

## Elemanları saymak

Her $p$ için $n_p > 1$ olduğunda bile eleman sayıları bir mertebeyi eleyebilir. Mertebesi $p$ asal olan iki farklı alt grup yalnızca $e$'de kesişir, çünkü kesişimleri mertebesi $p$'yi bölen bir alt gruptur. Bu yüzden mertebesi $p$ olan $n_p$ alt grup, mertebesi $p$ olan $n_p (p - 1)$ eleman içerir.

::: proposition prop:syl-not-simple (Bu mertebelerde basit grup yoktur)
$G$ bir grup olsun ve mertebesi $n$, $1 < n < 60$ koşulunu sağlasın ve asal olmasın. O zaman $G$ basit değildir.
:::

::: proof
$n$ bir asalın kuvvetiyse yukarıda gösterildiği gibi $G$ basit değildir. $n$'yi bölen bir $p$ asalı için @thm:syl-third yalnızca $n_p = 1$ değerine izin veriyorsa $G$ basit değildir. 60'ın altındaki bütün mertebelerin elle ya da aşağıdaki programla kontrolü altı mertebe bırakır: 12, 24, 30, 36, 48 ve 56. Bunları tek tek ele alırız ve $G$'nin basit olduğunu varsayarız, yani $n$'yi bölen her $p$ asalı için $n_p > 1$ olur.

1. $n = 12 = 4 \cdot 3$. O zaman $n_3 = 4$. Mertebesi 3 olan dört alt grup, mertebesi 3 olan $4 \cdot 2 = 8$ eleman içerir. Bir Sylow 2-alt grubunun 4 elemanı vardır ve hiçbirinin mertebesi 3 değildir, yani diğer 4 elemandan oluşur. Böylece yalnızca bir tane vardır ve $n_2 = 1$ olur; bu bir çelişkidir.
2. $n = 24 = 8 \cdot 3$ ya da $n = 48 = 16 \cdot 3$. O zaman $n_2 = 3$. $G$, üç Sylow 2-alt grubu üzerinde eşlemeyle etki etsin. Bu, bir $\rho : G \to S_3$ homomorfizması verir. Etki @thm:syl-second gereğince geçişli olduğundan çekirdeği $G$ değildir. $|G| > 6 = |S_3|$ olduğundan çekirdek $\{e\}$ de değildir. Demek ki çekirdek, $\{e\}$ ve $G$ dışında bir normal alt gruptur.
3. $n = 36 = 4 \cdot 9$. O zaman $n_3 = 4$ ve dört Sylow 3-alt grubu üzerindeki etki bir $G \to S_4$ homomorfizması verir. 2. durumdaki gibi çekirdeği $G$ değildir ve $36 > 24$ olduğundan $\{e\}$ de değildir.
4. $n = 30 = 2 \cdot 3 \cdot 5$. O zaman $n_3 = 10$ ve $n_5 = 6$. Bu, mertebesi 3 olan $10 \cdot 2 = 20$ eleman ve mertebesi 5 olan $6 \cdot 4 = 24$ eleman verir. Ama $20 + 24 = 44 > 30$.
5. $n = 56 = 8 \cdot 7$. O zaman $n_7 = 8$ ve bu, mertebesi 7 olan $8 \cdot 6 = 48$ eleman verir. Kalan 8 eleman, 1. durumdaki gibi tek Sylow 2-alt grubunu oluşturmalıdır, yani $n_2 = 1$ olur.

Her durum bir çelişkiyle biter, bu yüzden bu mertebelerde basit grup yoktur.
:::

@fig:syl-count-table içindeki ızgara, 60'a kadar olan mertebelerin nasıl dağıldığını gösterir. Asal kuvvet olmayan mertebelerin çoğunda yalnızca $n_p = 1$ değerine izin verilen bir $p$ vardır. 60, sayımların ve yukarıdaki argümanların açık bıraktığı ilk mertebedir ve Bölüm 6, $A_5$'in basit olduğunu gösterir.

::: figure fig:syl-count-table {fig=a3-syl-count-table width=0.95}
1'den 60'a kadar olan mertebeler, dört tonla gösterilmiştir. Tonlar asalları, diğer asal kuvvetleri, @thm:syl-third teoreminin bir $p$ için $n_p = 1$ olmasını zorunlu kıldığı mertebeleri ve açık bıraktığı yedi mertebeyi (12, 24, 30, 36, 48, 56 ve 60) işaretler. @prop:syl-not-simple ispatı, açık mertebelerin ilk altısını çözer. $A_5$'in mertebesi 60'tır.
:::

## Mertebeler için bir elek

İspatın ilk adımı mekaniktir, bu yüzden bir program onu bir sınıra kadar bütün mertebeler için yapabilir.

::: algorithm alg:syl-sieve (Üçüncü teoremin açık bıraktığı mertebeler)
Girdi: bir $B$ sınırı. Çıktı: asal kuvvet olmayan ve $n$'yi bölen her $p$ asalı için @thm:syl-third teoreminin bir $n_p > 1$ değerine izin verdiği $n \leq B$ mertebeleri.

1. 2'den $B$'ye kadar her $n$ için $n$'yi bölen asalları bulun.
2. Yalnızca bir asal varsa $n$ bir asal kuvvetidir: onu atlayın.
3. Aksi hâlde böyle her $p$ asalı için izin verilen sayıları @alg:syl-admissible ile bulun. Bir $p$ için izin verilen tek sayı 1 ise $n$'yi atlayın.
4. Diğer $n$'leri tutun.
:::

```go file=examples/A3/sylow/sylow.go region=sieve
for n := 2; n <= bound; n++ {
    ps := Primes(n)
    if len(ps) == 1 {
        continue // a prime power
    }
    left := true
    for _, p := range ps {
        if len(Admissible(n, p)) == 1 {
            left = false // n_p = 1 is forced
            break
        }
    }
    if left {
        open = append(open, n)
    }
}
```

200'ün altında elek 22 mertebe bırakır (@fig:syl-orders-ruled-out) ve test listeyi kontrol eder. Bunlardan ikisi basit grupların mertebesidir: $A_5$'in mertebesi 60 ve $\mathrm{GL}_3(\mathbb{F}_2)$'nin mertebesi 168. Bu grup da basittir ama burada ispatlamıyoruz. Diğer 20 mertebe için aynı türden daha ince argümanlar, o mertebede basit grup olmadığını gösterir. Bunlardan bazıları alıştırmalardadır.

::: figure fig:syl-orders-ruled-out {fig=a3-syl-orders-ruled-out width=0.95}
50'şerlik dört satırda 0'dan 199'a kadar olan sayılar. @alg:syl-sieve algoritmasının açık bıraktığı 22 mertebe, numaralarıyla uzun çentiklerle gösterilmiştir. $A_5$ ve $\mathrm{GL}_3(\mathbb{F}_2)$ basit gruplarının 60 ve 168 mertebeleri işaretlenmiştir. `examples/A3/sylow/` içindeki program listeyi hesaplar.
:::

::: check chk:syl-not-simple
1. Mertebesi 77 olan her grup neden devirlidir?
2. Mertebesi 21 olan bir grupta $n_7 = 1$ olsun. Bu grup basit midir?
3. İspatın 4. durumunda bir elemanın mertebesi neden aynı anda hem 3 hem 5 olamaz? Böylece iki sayım üst üste binmez.
4. Elek 100 ile 150 arasındaki hangi mertebeleri açık bırakır?
:::
