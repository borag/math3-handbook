---
title: Bir polinom için taahhüt
source: content/C9-cryptography/09-zero-knowledge/08-zkpf-kzg.md
source_hash: "1de05112"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.7, polinomlar arasındaki bir özdeşliği rastgele bir noktada test etti. Bunu kullanmak isteyen bir doğrulayıcının, polinomların o noktadaki değerlerine ve ispatlayıcının polinomları noktadan önce seçtiğine dair bir güvenceye ihtiyacı vardır. Bir polinom için taahhüt ikisini de verir. Kate, Zaverucha ve Goldberg [@kate2010], derece ne olursa olsun, taahhüt için bir grup elemanı ve açılan her değer için bir grup elemanı kullanan bir taahhüt buldular.

## Eşleşmeler

Şema bir araca daha ihtiyaç duyar. $\mathbb{G}$ ve $\mathbb{G}_T$, mertebesi bir $n$ asalı olan gruplar olsun; $\mathbb{G}$ toplamsal yazılsın ve $P$ ile üretilsin. Bir eşleşme, şu özellikleri taşıyan bir $\hat{e} : \mathbb{G} \times \mathbb{G} \to \mathbb{G}_T$ dönüşümüdür:
$$ \hat{e}(aP, bP) = \hat{e}(P, P)^{ab} \quad \text{şu değerler için: } a, b \in \mathbb{Z}/n\mathbb{Z}, \qquad \hat{e}(P, P) \ne 1 . $$ {#eq:zkpf-pairing}
Demek ki $\hat{e}(P, P)$, $\mathbb{G}_T$'yi üretir ve $A = aP$, $B = bP$, $A' = a'P$, $B' = b'P$ olmak üzere $\hat{e}(A, B) = \hat{e}(A', B')$ eşitliğinden $n$ modülünde $ab = a'b'$ elde ederiz. Bir eşleşme, gizli iki üssün bir çarpımını kontrol etmemizi sağlar. Bu bölümün oyuncak eşleşmesini Bölüm 7 verir (@prop:eccp-modified-pairing). $\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 + x$ eğrisinde $P = (568, 136)$ ile üretilen, $n = 17$ mertebeli grup üzerinde çalışır ve değerlerini 1'in $\mathbb{F}_{1019^2}$ içindeki 17. kökleri arasından alır.

## Kate, Zaverucha ve Goldberg'in şeması

Derece için bir $d$ sınırını sabit tutun. Bir ispatlayıcının, derecesi en çok $d$ olan bir $f \in (\mathbb{Z}/n\mathbb{Z})[X]$ polinomu için taahhütte bulunmasını ve sonradan $f(z)$ değerini, doğrulayıcının seçtiği bir $z$ noktasında bir ispatla açmasını sağlayan şemaya **polinom taahhüdü** (polynomial commitment) denir.

1. Kurulum: düzgün dağılımlı, gizli bir $s \in \mathbb{Z}/n\mathbb{Z}$ çekin, $(P, sP, s^2 P, \dots, s^d P)$ listesini yayımlayın ve $s$'yi yok edin.
2. Taahhüt: $f = \sum_{i=0}^{d} f_i X^i$ için listeden $C = \sum_{i} f_i \, (s^i P) = f(s) P$ hesaplayın.
3. $z$'de açılış: $y = f(z)$ alın. O zaman $z$, $f - y$'nin bir köküdür, bu yüzden $X - z$'ye bölme kalan bırakmaz ve derecesi $d$'den küçük bir $q$ polinomu için $f - y = (X - z)\, q$ olur. İspat, listeden hesaplanan $\pi = q(s) P$'dir.
4. Kontrol: şu sağlanıyorsa $(z, y, \pi)$'yi kabul edin:
$$ \hat{e}(C - yP, \, P) = \hat{e}(\pi, \, sP - zP) . $$ {#eq:zkpf-kzg}

Dürüst bir açılış geçer: @eq:zkpf-pairing gereğince iki taraf da $\hat{e}(P, P)^{q(s)(s - z)}$'ye eşittir, çünkü $f(s) - y = (s - z) q(s)$'dir. Her $d$ için taahhüt ve ispat birer grup elemanıdır. Kontrol iki eşleşmeye mal olur.

Güvenlik, Boneh ve Boyen'in bir varsayımına dayanır [@bonehboyen2008]. $d$-güçlü Diffie-Hellman varsayımı şunu söyler: düzgün dağılımlı bir $s$ için $(P, sP, \dots, s^d P)$ listesini alan her verimli algoritmanın, $c \ne -s$ olan bir $(c, \frac{1}{s + c} P)$ ikilisi döndürme olasılığı ihmal edilebilirdir. Bu cildin diğer varsayımları gibi, ispatlanmış değildir.

::: proposition prop:zkpf-kzg (Polinom taahhüdünün bağlayıcılığı)
$\mathcal{A}$, kurulumun listesini alsın ve $C$'yi, bir $z$ noktasını ve $y \ne y'$ olmak üzere ikisi de @eq:zkpf-kzg kontrolünden geçen iki $(y, \pi)$ ve $(y', \pi')$ açılışını döndürsün. Bunu $\varepsilon$ olasılıkla başardığını varsayalım. O zaman, süresi $\mathcal{A}$'nınki artı $O(\log n)$ grup işlemi olan bir algoritma, $\varepsilon$ olasılıkla, $c \ne -s$ olan bir $(c, \frac{1}{s + c} P)$ ikilisi döndürür.
:::

::: proof
$\mathcal{B}$ algoritması listeyi alır ve $\mathcal{A}$'yı onun üzerinde çalıştırır. $\mathcal{A}$'nın başarılı olduğunu varsayalım. $zP = sP$ ise $\mathcal{B}$, $s = z$ değerini bilir ve $(1 - z, P)$ döndürür; gerçekten $s + (1 - z) = 1$'dir. Aksi hâlde $s - z \ne 0$ olur. $\pi = uP$ ve $\pi' = u'P$ yazın. İki kontrol, @eq:zkpf-pairing gereğince şunu verir:
$$ t - y = u (s - z) , \qquad t - y' = u' (s - z) \qquad \text{modül } n , $$
burada $C = tP$'dir. Çıkarın: $y' - y = (u - u')(s - z)$. Demek ki $\frac{1}{s - z} P = (y' - y)^{-1} (\pi - \pi')$ olur ve $\mathcal{B}$, $(-z, (y' - y)^{-1}(\pi - \pi'))$ döndürür. Burada $-z \ne -s$'dir. İki durum da $\mathcal{A}$'nın çalıştırılmasının ötesinde sabit sayıda nokta katı, yani $O(\log n)$ grup işlemi gerektirir.
:::

Taahhüt polinomun kendisini de bağlar. $C$'nin, dereceleri en çok $d < n$ olan $f$ ve $f' \ne f$ olarak açıldığını varsayalım. @prop:idom-roots gereğince $f - f'$'nün en çok $d$ kökü vardır, bu yüzden bir $z$ için $f(z) \ne f'(z)$ olur. $f$ ve $f'$'nün $z$'deki dürüst açılışlarının ikisi de geçer ve @prop:zkpf-kzg uygulanır.

Gizli $s$ yok edilmelidir. Onu bilen kişi $C = f(s)P$'yi $z \ne s$ noktasında herhangi bir $y'$ değerine, $\pi' = \frac{f(s) - y'}{s - z} P$ ispatıyla açabilir. Taahhüt $f$'yi gizlemez de: $f$'nin sabit bir fonksiyonudur, bu yüzden $f$ için bir tahmin test edilebilir. Makale [@kate2010], Pedersen taahhüdündeki gibi ikinci bir üreteç ekler ve taahhüt o zaman $f$'yi mükemmel biçimde gizler.

::: example ex:zkpf-kzg (17 mertebeli grupta bir taahhüt)
$n = 17$, $P = (568, 136)$, $d = 2$ ve gizli $s = 6$ alın. $36 \equiv 2 \pmod{17}$ olduğundan liste $(P, 6P, 36P) = ((568, 136), (824, 862), (48, 155))$'tir. $f = X^2 + 3X + 2$ için taahhütte bulunun: $C = 2P + 3 \cdot (6P) + (36P) = f(6)P = 56P = 5P = (969, 555)$.

$z = 4$'te açın. O zaman $y = f(4) = 30 \equiv 13$ ve 17 modülünde $f - 13 = X^2 + 3X - 11 = (X - 4)(X + 7)$ olur. Demek ki $q = X + 7$ ve $\pi = q(6)P = 13P = (493, 398)$'dir. Kontrolde $C - yP = (5 - 13)P = 9P$ ve $sP - zP = 2P = (48, 155)$'tir. Sol taraf $\hat{e}(P, P)^{9}$, sağ taraf ise $26 \equiv 9 \pmod{17}$ olduğundan $\hat{e}(P, P)^{13 \cdot 2} = \hat{e}(P, P)^{9}$'dur. Noktaları bir program eğrinin grup kuralıyla hesapladı ve bu arada Bölüm 7'deki $11P = (824, 157)$ değerini kontrol etti.
:::

## Hesaplamaların kısa ispatları

Şimdi parçalar birleşir. Bir ispatlayıcının, derecesi en çok $d$ olan polinomlar için $f g = h$ gibi bir polinom özdeşliği iddia ettiğini varsayalım. $f$, $g$ ve $h$ için taahhütte bulunur. Doğrulayıcı düzgün dağılımlı bir $z$ seçer ya da Kısım 9.6'daki gibi $z$'yi taahhütlerin bir özeti olarak alır. İspatlayıcı üç değeri $z$'de açar ve doğrulayıcı $f(z) g(z) = h(z)$ olduğunu kontrol eder. $fg \ne h$ ise, derecesi en çok $2d$ olan, sıfırdan farklı $fg - h$ polinomu, @lem:zkpf-schwartz-zippel gereğince $z$'de en çok $2d/n$ olasılıkla sıfır olur. @prop:zkpf-kzg içindeki bağlayıcılık, ispatlayıcının değerleri $z$'yi gördükten sonra değiştirmesini engeller. Bu henüz tam bir ispat değildir. Argüman, ispatlayıcının taahhütlerinin arkasındaki, derecesi en çok $d$ olan polinomları bilmesini de gerektirir ve @prop:zkpf-kzg bunu göstermez. Bunun için daha güçlü bir varsayım gerekir. Böyle bir çerçeve, Fuchsbauer, Kiltz ve Loss'un cebirsel grup modelidir [@fuchsbauerkiltzloss2018]. Orada saldırganın döndürdüğü her grup elemanı, onu saldırganın aldığı elemanlarla yazmanın bir yoluyla birlikte gelir, bu yüzden $C$ de bir polinomun katsayılarıyla birlikte gelir.

Büyüklüğü sabit olan bir hesaplama bu biçimde yazılabilir. Adımları, hesaplamanın geçtiği değerler üzerinde polinom özdeşliklerinden oluşan bir liste olur. O zaman ispatta birkaç grup elemanı vardır ve kontrol birkaç eşleşme gerektirir; bu, hesaplamanın kendisinden çok daha az iştir. Bu tür ispatlara özlü argümanlar denir. Bunlar ispat değil argümandır, çünkü sağlamlıkları yalnızca verimli ispatlayıcılara karşı ve bir varsayım altında sağlanır. Kısım 9.7'deki Bulletproofs için olduğu gibi, bir körleme adımıyla sıfır bilgili de olurlar.

::: check chk:zkpf-kzg
1. @ex:zkpf-kzg içinde $f$'yi $z = 1$'de açın. $y$'yi, $q$ polinomunu, $\pi$'nin üssünü ve @eq:zkpf-kzg içindeki iki üssü verin.
2. $s = 6$ olduğunu bilen bir ispatlayıcının, @ex:zkpf-kzg içindeki $C = 5P$ taahhüdünü $z = 4$'te $y' = 0$ değerine nasıl açtığını gösterin.
3. Derecesi 1000 olan bir polinom için taahhütte bulunuluyor. Taahhüt ve bir açılış kaç grup elemanı gerektirir ve polinomun kendisi $n$ modülünde kaç sayı gerektirirdi?
:::
