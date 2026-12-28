---
title: Kısa ispatlar
source: content/C9-cryptography/09-zero-knowledge/07-zkpf-short.md
source_hash: "fae7978f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buraya kadarki ispatlar önermeyle birlikte büyür: her köşe için bir kutu ve çok sayıda tur. Bir gruptaki vektörler hakkındaki önermeler için çok daha kısa ispatlar vardır. Bu kısım, $n$ uzunluğundaki iki vektör hakkında bir önermenin $2 \log_2 n$ grup elemanı ve iki sayıyla ispatlandığı bir ispat kurar. Onu iki araç taşır: sıfır olmayan bir polinom rastgele bir noktada seyrek olarak sıfırdır ve bir vektör rastgele bir meydan okumayla yarı uzunluğuna katlanabilir.

## Rastgele noktalarda polinomlar

::: lemma lem:zkpf-schwartz-zippel (Schwartz ve Zippel)
$F$ bir cisim, $S \subseteq F$ sonlu bir küme ve $f \in F[X_1, \ldots, X_m]$, toplam derecesi $d$ olan, sıfırdan farklı bir polinom olsun. $r_1, \ldots, r_m$ bağımsızsa ve $S$ içinde düzgün dağılıyorsa şu sağlanır:
$$ \Pr[f(r_1, \ldots, r_m) = 0] \le \frac{d}{\lvert S \rvert} . $$ {#eq:zkpf-schwartz-zippel}
:::

$m = 1$ için bu, köklerin sayısı için sınırdır (@prop:idom-roots): $f$'nin en çok $d$ kökü vardır, bu yüzden $\lvert S \rvert$ değerin en çok $d$ tanesi sıfırdır. Genel durum, $f$, katsayıları diğer değişkenlerin polinomları olan bir $X_m$ polinomu olarak yazılıp $m$ üzerinde tümevarımla çıkar. İspat @exr:zkpf-schwartz-zippel alıştırmasıdır; lemma Schwartz'a [@schwartz1980] ve Zippel'e [@zippel1979] aittir. @fig:zkpf-schwartz-zippel, $\mathbb{F}_{13}$ üzerinde 2. dereceden iki polinomu gösterir. Lemma 169 nokta arasında $2 \cdot 13 = 26$ sıfıra izin verir.

::: figure fig:zkpf-schwartz-zippel {fig=c9-zkpf-schwartz-zippel width=0.95}
Toplam derecesi 2 olan iki polinomun $\mathbb{F}_{13}^2$ içindeki sıfırları. (a) $(X - Y)(X + Y - 1)$ iki doğru üzerinde, $13 + 13 - 1 = 25$ noktada sıfırdır, çünkü doğrular $(7, 7)$'de kesişir. (b) $X^2 + Y^2 - 1$, 12 noktada sıfırdır. İkisi de 26 noktalık sınırın, yani $2/13$ oranının altında kalır ve birincisi ona neredeyse ulaşır.
:::

Lemma, bir özdeşliğin kontrolünü tek bir noktadaki kontrole dönüştürür. Derecesi en çok $d$ olan ve büyük bir cismin rastgele bir noktasında aynı değeri alan iki polinom, $d/\lvert F \rvert$ olasılık dışında eşittir. Mertebesi $q \approx 2^{256}$ olan bir grupta bu, $d = 2^{30}$ için bile ihmal edilebilirdir. Kısım 9.8 bu fikir üzerine bir taahhüt kurar.

## Bir vektörü katlamak

$\mathbb{G}$, mertebesi bir $q$ asalı olan bir grup olsun ve bir $\mathbf{g} \in \mathbb{G}^n$ vektörü ile $\mathbf{a} \in (\mathbb{Z}/q\mathbb{Z})^n$ için $\mathbf{g}^{\mathbf{a}} = g_1^{a_1} \cdots g_n^{a_n}$ yazalım. $\mathbf{g}, \mathbf{h} \in \mathbb{G}^n$ ve $u \in \mathbb{G}$, dürüst bir kurulumdan gelen ve aralarında bilinen hiçbir bağıntı olmayan üreteçler olsun. İspatlayıcı $\mathbf{a}, \mathbf{b}$ vektörlerini bilir ve ortak girdi şudur:
$$ P = \mathbf{g}^{\mathbf{a}} \, \mathbf{h}^{\mathbf{b}} \, u^{\langle \mathbf{a}, \mathbf{b} \rangle} . $$ {#eq:zkpf-ipa-statement}
Bu, iki vektör ve onların iç çarpımı için bir Pedersen taahhüdüdür. $\mathbf{a}$ ve $\mathbf{b}$'yi göndermek, ispatlayıcının $P$'yi açabildiğini $2n$ sayıyla ispatlardı. Bootle ve arkadaşlarının [@bootle2016], Bünz ve arkadaşlarının [@bunz2018] verdiği biçimdeki **iç çarpım argümanı** (inner-product argument) bunu çok daha azıyla yapar.

$n$ çift olsun, iki yarı için $\mathbf{a} = (\mathbf{a}_L, \mathbf{a}_R)$ yazın; $\mathbf{b}$, $\mathbf{g}$ ve $\mathbf{h}$ için de aynısını yapın. Bir $x \ne 0$ meydan okuması için şunları alın:
$$ \mathbf{a}' = x \mathbf{a}_L + x^{-1} \mathbf{a}_R , \quad \mathbf{b}' = x^{-1} \mathbf{b}_L + x \mathbf{b}_R , \quad \mathbf{g}' = \mathbf{g}_L^{x^{-1}} \circ \mathbf{g}_R^{x} , \quad \mathbf{h}' = \mathbf{h}_L^{x} \circ \mathbf{h}_R^{x^{-1}} , $$ {#eq:zkpf-fold}
burada $\circ$, eleman eleman çarpar. Yeni vektörlerin her birinin uzunluğu $n/2$'dir. Çarpımları açın. $g_{L,i}^{a_{L,i}}$ ve $g_{R,i}^{a_{R,i}}$ terimleri değişmeden geri gelir, $\langle \mathbf{a}_L, \mathbf{b}_L \rangle$ ve $\langle \mathbf{a}_R, \mathbf{b}_R \rangle$ de öyle; çapraz terimler ise $x^2$ ya da $x^{-2}$ taşır:
$$ \mathbf{g}'^{\mathbf{a}'} \mathbf{h}'^{\mathbf{b}'} u^{\langle \mathbf{a}', \mathbf{b}' \rangle} = L^{x^2} P R^{x^{-2}}, \quad L = \mathbf{g}_R^{\mathbf{a}_L} \mathbf{h}_L^{\mathbf{b}_R} u^{\langle \mathbf{a}_L, \mathbf{b}_R \rangle}, \quad R = \mathbf{g}_L^{\mathbf{a}_R} \mathbf{h}_R^{\mathbf{b}_L} u^{\langle \mathbf{a}_R, \mathbf{b}_L \rangle} . $$ {#eq:zkpf-fold-identity}
Demek ki ispatlayıcı $L$ ve $R$'yi $x$'i görmeden önce gönderirse iki taraf da $P' = L^{x^2} P R^{x^{-2}}$ değerini hesaplayabilir ve $n$ uzunluğundaki $(\mathbf{g}, \mathbf{h}, P)$ için önerme, $n/2$ uzunluğundaki $(\mathbf{g}', \mathbf{h}', P')$ için önermeye dönüşür.

::: algorithm alg:zkpf-inner-product (İç çarpım argümanı)
1. girdi: $n$, 2'nin bir kuvveti olmak üzere $\mathbf{g}, \mathbf{h} \in \mathbb{G}^n$, $u$ ve $P$; ispatlayıcı için @eq:zkpf-ipa-statement eşitliğini sağlayan $\mathbf{a}$ ve $\mathbf{b}$
2. $n > 1$ olduğu sürece:
3. $\quad$ $\mathcal{P}$: @eq:zkpf-fold-identity içindeki $L$ ve $R$'yi gönderin
4. $\quad$ $\mathcal{V}$: düzgün dağılımlı bir $x \in (\mathbb{Z}/q\mathbb{Z}) \setminus \{0\}$ gönderin
5. $\quad$ ikisi de: $\mathbf{g}, \mathbf{h}$ yerine @eq:zkpf-fold içindeki $\mathbf{g}', \mathbf{h}'$'yü, $P$ yerine $L^{x^2} P R^{x^{-2}}$'yi koyun; $\mathcal{P}$ ayrıca $\mathbf{a}, \mathbf{b}$ yerine $\mathbf{a}', \mathbf{b}'$'yü koyar; $n$ yerine de $n/2$ konur
6. $\mathcal{P}$: geriye kalan $a$ ve $b$ sayılarını gönderin
7. $\mathcal{V}$: $P = g^a h^b u^{ab}$ ise kabul edin
:::

Kod iki tarafı da çalıştırır. Her meydan okumayı, Kısım 9.6'nın bir yöntemiyle, $P$, $L$ ve $R$'nin bir özeti olarak alır; bunun yerine düzgün dağılımlı bir meydan okumayla @alg:zkpf-inner-product olur. Üreteçler kurulumla sabitlenmiştir ve tam bir özet girdisi, Kısım 9.6'nın istediği gibi, onları da belirtir.

```go file=examples/C9/zkproofs/ipa.go region=folding
// IPAProve folds the vectors a and b, of length a power of two, until one
// number of each is left. At each level it sends L and R; the challenge x
// is the hash of P, L and R. The generators and the vectors fold by x and
// 1/x, and P becomes L^(x^2) P R^(x^-2).
func IPAProve(g, h []int64, u, p int64, a, b []int64) IPAProof {
    var pf IPAProof
    for len(a) > 1 {
        n := len(a) / 2
        aL, aR, bL, bR := a[:n], a[n:], b[:n], b[n:]
        gL, gR, hL, hR := g[:n], g[n:], h[:n], h[n:]
        L := Mul(MultiExp(gR, aL), MultiExp(hL, bR), Exp(u, Inner(aL, bR)))
        R := Mul(MultiExp(gL, aR), MultiExp(hR, bL), Exp(u, Inner(aR, bL)))
        pf.L, pf.R = append(pf.L, L), append(pf.R, R)
        x := Challenge(p, L, R)
        xi := Inv(x, Q)
        g2, h2 := make([]int64, n), make([]int64, n)
        a2, b2 := make([]int64, n), make([]int64, n)
        for i := 0; i < n; i++ {
            g2[i] = Mul(Exp(gL[i], xi), Exp(gR[i], x))
            h2[i] = Mul(Exp(hL[i], x), Exp(hR[i], xi))
            a2[i] = Mod(aL[i]*x+aR[i]*xi, Q)
            b2[i] = Mod(bL[i]*xi+bR[i]*x, Q)
        }
        p = Mul(Exp(L, x*x), p, Exp(R, xi*xi))
        g, h, a, b = g2, h2, a2, b2
    }
    pf.A, pf.B = a[0], b[0]
    return pf
}

// IPAVerify folds the generators and P in the same way, and at the end
// checks P = g^a h^b u^(ab) with one generator of each kind.
func IPAVerify(g, h []int64, u, p int64, pf IPAProof) bool {
    for k := range pf.L {
        L, R := pf.L[k], pf.R[k]
        x := Challenge(p, L, R)
        xi := Inv(x, Q)
        n := len(g) / 2
        g2, h2 := make([]int64, n), make([]int64, n)
        for i := 0; i < n; i++ {
            g2[i] = Mul(Exp(g[i], xi), Exp(g[n+i], x))
            h2[i] = Mul(Exp(h[i], x), Exp(h[n+i], xi))
        }
        p = Mul(Exp(L, x*x), p, Exp(R, xi*xi))
        g, h = g2, h2
    }
    return len(g) == 1 && p == Mul(Exp(g[0], pf.A), Exp(h[0], pf.B), Exp(u, pf.A*pf.B))
}
```

::: theorem thm:zkpf-inner-product (İç çarpım argümanı)
$n = 2^k$ olsun. O zaman @alg:zkpf-inner-product algoritmasının şu özellikleri vardır.

1. Dürüst ispatlayıcı her zaman kabul edilir.
2. İspatlayıcı $2k = 2 \log_2 n$ grup elemanı ve iki sayı gönderir, doğrulayıcı ise $O(n)$ üs alma yapar.
3. Bir ağaç oluşturan, kabul edilen konuşmalar alın: her düzeyde, dört farklı $x^2$ değeri olan dört $x$ meydan okuması. $4^k = n^2$ yapraklı böyle bir ağaçtan verimli bir algoritma ya $P$'nin @eq:zkpf-ipa-statement içindeki gibi bir $(\mathbf{a}, \mathbf{b})$ açılışını ya da üreteçler arasında aşikâr olmayan bir $\mathbf{g}^{\mathbf{e}} \mathbf{h}^{\mathbf{f}} u^{c} = 1$ bağıntısını hesaplar.
:::

::: proof
Madde 1, düzey düzey, @eq:zkpf-fold-identity eşitliğinden çıkar ve son kontrol, $n = 1$ için @eq:zkpf-ipa-statement eşitliğidir. Madde 2 için, $k$ düzeyin her biri $L$ ve $R$ gönderir. Doğrulayıcı $n/2, n/4, \ldots, 1$ uzunluğundaki vektörlere katlar; bunun maliyeti $2(n/2 + n/4 + \cdots + 1) \cdot 2 < 4n$ üs almadır.

Madde 3 için ağaçta yapraklardan köke doğru çıkarız. Bir yaprakta iki $a, b$ sayısı kontrolden geçer, bu yüzden o yaprağın $P$'sini açar. $\mathbf{g}, \mathbf{h}, u$ üreteçleri, $P$ elemanı, $L, R$ mesajları ve meydan okumaları $x_1, \ldots, x_4$ olan dört çocuğuyla bir düğüm alın; burada $y_i = x_i^2$ değerlerinin hepsi farklıdır. Her çocuğun, katlanmış üreteçler için $P_i = L^{y_i} P R^{1/y_i}$ elemanının bir $(\mathbf{a}'_i, \mathbf{b}'_i)$ açılışına sahip olduğunu varsayalım. @eq:zkpf-fold gereğince bu, $P_i$'yi $\mathbf{g}, \mathbf{h}, u$'nun kuvvetlerinin bir çarpımı olarak yazar; üsler şunlardır:
$$ \rho_i = \bigl( x_i^{-1} \mathbf{a}'_i, \; x_i \mathbf{a}'_i, \; x_i \mathbf{b}'_i, \; x_i^{-1} \mathbf{b}'_i, \; \langle \mathbf{a}'_i, \mathbf{b}'_i \rangle \bigr) , $$
bu, $\mathbf{g}_L, \mathbf{g}_R, \mathbf{h}_L, \mathbf{h}_R, u$ sırasında $2n + 1$ sayılık bir listedir. $y_1, y_2, y_3$ birbirinden ve sıfırdan farklı olduğundan $\sum_{i \le 3} \nu_i = 1$, $\sum_{i \le 3} \nu_i y_i = 0$, $\sum_{i \le 3} \nu_i / y_i = 0$ sisteminin bir çözümü vardır: $i$'inci sütunu $y_i$ ile çarptıktan sonra matrisi, $y_i$'lerin bir Vandermonde matrisi olur. O zaman $\prod_i P_i^{\nu_i} = P$ olur, bu yüzden $\pi = \sum_i \nu_i \rho_i$, $P$'yi üreteçlerle yazar. Aynı biçimde $L$ için $\lambda$, $R$ için $\mu$ üslerini buluruz.

Şimdi $P_i = L^{y_i} P R^{1/y_i}$ iki biçimde yazılmıştır: $\rho_i$ ile ve $\pi + y_i \lambda + y_i^{-1} \mu$ ile. İki liste bir $i \le 4$ için farklıysa farkları üreteçler arasında aşikâr olmayan bir bağıntıdır. Aksi hâlde dört $i$'nin hepsi için aynıdırlar. $\pi = (\mathbf{p}_L, \mathbf{p}_R, \mathbf{s}_L, \mathbf{s}_R, t)$ yazın; $\lambda$ ve $\mu$ için de aynısını yapın. $\mathbf{g}_L$ ve $\mathbf{g}_R$ için olan parçalar şunu verir:
$$ x_i^{-1} \mathbf{a}'_i = \mathbf{p}_L + y_i \lambda_{gL} + y_i^{-1} \mu_{gL} , \qquad x_i \mathbf{a}'_i = \mathbf{p}_R + y_i \lambda_{gR} + y_i^{-1} \mu_{gR} . $$
Birinciyi $y_i^2$, ikinciyi $y_i$ ile çarpın ve çıkarın. Bu, her elemanda, dört $y = y_i$ değerinde $\lambda_{gL} y^3 + (\mathbf{p}_L - \lambda_{gR}) y^2 + (\mu_{gL} - \mathbf{p}_R) y - \mu_{gR} = 0$ verir. Derecesi en çok 3 olan ve dört kökü bulunan bir polinom sıfırdır (@prop:idom-roots), bu yüzden $\lambda_{gL} = 0$, $\mu_{gL} = \mathbf{p}_R$ ve $\mu_{gR} = 0$ olur ve birinci denklem $\mathbf{a}'_i = x_i \mathbf{p}_L + x_i^{-1} \mathbf{p}_R$ biçimini alır. $\mathbf{h}$ için olan parçalar aynı biçimde $\mathbf{b}'_i = x_i^{-1} \mathbf{s}_L + x_i \mathbf{s}_R$ verir. $u$ için olan parça $\langle \mathbf{a}'_i, \mathbf{b}'_i \rangle = t + y_i \lambda_u + y_i^{-1} \mu_u$'dur. $\mathbf{a}'_i$ ve $\mathbf{b}'_i$'nün bu biçimleriyle sol tarafı $\langle \mathbf{p}, \mathbf{s} \rangle + y_i \langle \mathbf{p}_L, \mathbf{s}_R \rangle + y_i^{-1} \langle \mathbf{p}_R, \mathbf{s}_L \rangle$'dir. $y_i$ ile çarptıktan sonra iki taraf da $y_i$'nin, derecesi en çok 2 olan ve dört noktada aynı değeri alan polinomlarıdır, bu yüzden $t = \langle \mathbf{p}, \mathbf{s} \rangle$ olur. Demek ki $(\mathbf{p}, \mathbf{s})$, $P$'yi açar.

Bir düğümün üreteçleri arasındaki bir bağıntı, ebeveyninin üreteçleri arasında bir bağıntı verir: $\mathbf{g}' = \mathbf{g}_L^{x^{-1}} \circ \mathbf{g}_R^{x}$ ve $\mathbf{h}'$'yü yerine koyun; $g'_j$'nün bir $e \ne 0$ üssü, $x^{-1} e \ne 0$ ve $x e$ üsleri olur. Demek ki herhangi bir yerde bulunan bir bağıntı kökte bir bağıntıya dönüşür. Her düğüm polinom sayıda işleme mal olur ve $2 n^2$'den az düğüm vardır.
:::

Aşikâr olmayan bir bağıntıyı bulmak, bir ayrık logaritma bulmak kadar zordur. $y = g^\alpha$ verildiğinde $2n + 1$ üretecin her birini, yeni ve düzgün dağılımlı $s_j, t_j$ ile $g^{s_j} y^{t_j}$ olarak alın. Her üreteç düzgün dağılır ve hepsi verildiğinde her $t_j$ hâlâ düzgün dağılır. Hepsi birden sıfır olmayan $e_j$ üsleriyle bir bağıntı $\sum_j e_j s_j + \alpha \sum_j e_j t_j = 0$ verir ve $1 - 1/q$ olasılıkla $\sum_j e_j t_j \ne 0$ olur. O zaman, @thm:zkpf-pedersen ispatındaki gibi, $\alpha = -\sum_j e_j s_j / \sum_j e_j t_j$'dir. Doğrulayıcıyı ihmal edilebilir olmayan bir olasılıkla ikna eden bir ispatlayıcı, bir çıkarıcının madde 3'teki gibi bir ağacı beklenen polinom zamanda bulmasını sağlar [@bootle2016]. Demek ki argüman verimli ispatlayıcılar için sağlamdır: bir açılış bilmeleri gerekir.

Argüman bu hâliyle sıfır bilgili değildir. Son $a$ ve $b$ sayıları ile $L$ ve $R$ elemanları, $\mathbf{a}$ ve $\mathbf{b}$ hakkında bir şeyler söyler. Bulletproofs, onları gizlemek için rastgele körleme vektörleri ekler ve argümanı, taahhüt edilmiş bir sayının bir aralıkta bulunduğunu $2 \log_2 n + O(1)$ grup elemanıyla ispatlamak için kullanır [@bunz2018] (@exr:zkpf-bulletproofs).

::: example ex:zkpf-ipa (8 uzunluğu için argüman)
$q = 1019$ olan örnek grupta $\mathbf{g}$ olarak $2, 3, \ldots, 19$ asallarının, $\mathbf{h}$ olarak $23, \ldots, 53$ asallarının 2039 modülündeki karelerini ve $u = 59^2 \bmod 2039 = 1442$ alın. $\mathbf{a} = (1, 2, \ldots, 8)$ ve $\mathbf{b} = (8, 7, \ldots, 1)$ olsun; o zaman $\langle \mathbf{a}, \mathbf{b} \rangle = 120$'dir. Kodun bir çalıştırması $P = 988$ verir. Üç düzey $(L, R) = (575, 1022)$, $(1863, 745)$ ve $(81, 1435)$ gönderir ve özetle bulunan meydan okumalar $x = 516, 467, 91$'dir. Birinci düzeyden sonra $\mathbf{a}' = (360, 641, 922, 184)$ olur; örneğin $516^{-1} \equiv 784 \pmod{1019}$ olduğundan $1 \cdot 516 + 5 \cdot 516^{-1} \equiv 360$'tır. Son değerler $a = b = 753$'tür ve $P = g^{753} h^{753} u^{753^2}$ kontrolü katlanmış $g$ ve $h$ için sağlanır. İspatta 6 grup elemanı ve 2 sayı vardır; buna karşılık $\mathbf{a}$ ve $\mathbf{b}$ için 16 sayı gerekir. $n = 2^{20}$ için 40 grup elemanı ve 2 sayı olurdu. @fig:zkpf-folding, $\mathbf{a}$'nın katlanmasını gösterir.
:::

::: figure fig:zkpf-folding {fig=c9-zkpf-folding width=0.95}
@ex:zkpf-ipa içindeki $\mathbf{a}$ vektörünün 8 uzunluğundan 1 uzunluğuna katlanması. Her satır, üstündeki satırdan $x \mathbf{a}_L + x^{-1} \mathbf{a}_R$ olarak gelir; burada $\mathbf{a}_L$ boyalı sol yarıdır. Her düzeyde ispatlayıcı önce sağda gösterilen $L$ ve $R$'yi gönderir, sonra $x$ meydan okumasını alır. Burada $\mathbf{b}$, her satırda $\mathbf{a}$'nın ters sıralanmış hâlidir, bu yüzden aynı 753 sayısında biter.
:::

::: check chk:zkpf-short
1. Derecesi 10 olan, üç değişkenli, sıfırdan farklı bir polinomun $\mathbb{F}_{101}^3$'ün düzgün dağılımlı bir noktasındaki değeri hesaplanıyor. Değerin 0 olma olasılığını sınırlayın.
2. İspatlayıcı neden $L$ ve $R$'yi $x$'i almadan önce göndermelidir? $x$'i önceden bilse ne yapabilirdi?
3. $n = 1024$ için argüman kaç grup elemanı gönderir ve doğrudan ispat kaç sayı gönderirdi?
:::
