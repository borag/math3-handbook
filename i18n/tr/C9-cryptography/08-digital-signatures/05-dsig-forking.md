---
title: Çatallanma lemması
source: content/C9-cryptography/08-digital-signatures/05-dsig-forking.md
source_hash: "a6cc24f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fiat ve Shamir, Schnorr'unki gibi bir protokolden doğrulayıcının nasıl kaldırılacağını gördüler [@fiatshamir1987]. İspatlayıcı meydan okumayı, taahhüdün ve mesajın özeti olarak kendisi hesaplar. O zaman bir imza, anahtar olmadan kimsenin üretemeyeceği bir konuşma kaydıdır. Bunu ispatlamak için bir taklitçiyi, tek bir taahhütle ve özet fonksiyonunun iki cevabıyla iki kez çalıştırır ve anahtarı @eq:dsig-extract içindeki gibi okuruz. Bunun başarılı olma olasılığını sınırlayan lemmaya **çatallanma lemması** (forking lemma) denir. Lemma Pointcheval ve Stern'e aittir [@pointchevalstern2000]; biz Bellare ve Neven'in genel biçimini ispatlıyoruz [@bellareneven2006].

## Schnorr imzaları

$H$, değerleri $\mathbb{Z}/q\mathbb{Z}$ içinde olan bir özet fonksiyonu olsun. Değerleri $\{0,1\}^\ell$ içinde olan bir özet bir sayı olarak okunur ve $q$ modülüne indirgenir. Düzgün dağılımlı bir kelime için bu, $\mathbb{Z}/q\mathbb{Z}$ üzerindeki düzgün dağılıma istatistiksel uzaklığı en çok $q/2^{\ell}$ olan bir değer verir. Demek ki $\ell$, $\log_2 q + \lambda$'dan büyük olduğunda, her sorgu için avantajda $q/2^\ell$ kadar bir bedelle, değerleri düzgün dağılımlı sayabiliriz.

::: definition def:dsig-schnorr (Schnorr imzası)
$g$, mertebesi bir $q$ asalı olan bir grubu üretsin ve $H$, $(R, m)$ ikililerini $\mathbb{Z}/q\mathbb{Z}$'ye göndersin. **Schnorr imzası** (Schnorr signature) şemasının anahtarları Schnorr'un protokolünün anahtarlarıdır: düzgün dağılımlı bir $x \in \mathbb{Z}/q\mathbb{Z}$ ve $y = g^x$. $m$'yi imzalamak için protokolü $e = H(R, m)$ meydan okumasıyla çalıştırın; imza $(R, s)$'dir. $m$ için $(R, s)$'yi doğrulamak üzere $e = H(R, m)$ hesaplayın ve $g^s = R \, y^e$ eşitliğini test edin.
:::

::: algorithm alg:dsig-schnorr (Schnorr imzaları ve anahtar çıkarma)
1. anahtar: düzgün dağılımla bir $x \in \mathbb{Z}/q\mathbb{Z}$ çekin; açık anahtar $y = g^x$'tir
2. $m$'yi imzalama: düzgün dağılımla yeni bir $k \in \mathbb{Z}/q\mathbb{Z}$ nonce'u çekin ve $R := g^k$ alın
3. $\quad$ $e := H(R, m)$ ve $s := k + e x \bmod q$; $(R, s)$ döndürün
4. $m$ için $(R, s)$'yi doğrulama: $e := H(R, m)$; $g^s = R \, y^e$ ise 1 döndürün
5. anahtar çıkarma: özet değerleri $e \ne e'$ olan iki geçerli $(R, s)$ ve $(R, s')$ imzasından $x = (s - s') (e - e')^{-1} \bmod q$ döndürün
:::

Doğrulama, $R$'nin grupta bulunup bulunmadığını ayrıca test etmeyi gerektirmez: $g^s = R y^e$ ise $R = g^s y^{-e}$ gruptadır. `signatures` paketi, özet olarak $q$ modülüne indirgenmiş SHA-256 ile imzalar. Testleri örnek grupta 200 mesaj imzalar ve imzaları doğrular. Ayrıca aynı nonce'lu iki imzanın, algoritmanın son satırıyla anahtarı verdiğini kontrol eder.

```go file=examples/C9/signatures/schnorr.go region=sign
// Challenge returns H(R, m): SHA-256 of R, written with as many bytes as P,
// and of the message, read as a number modulo Q.
func (gr Group) Challenge(R *big.Int, msg []byte) *big.Int {
    h := sha256.New()
    h.Write(R.FillBytes(make([]byte, (gr.P.BitLen()+7)/8)))
    h.Write(msg)
    e := new(big.Int).SetBytes(h.Sum(nil))
    return e.Mod(e, gr.Q)
}

// Sign returns a Schnorr signature (R, s) on msg with the key x. The nonce k
// comes from r and must never be used again.
func (gr Group) Sign(x *big.Int, msg []byte, r io.Reader) (R, s *big.Int, err error) {
    k, err := Uniform(r, gr.Q)
    if err != nil {
        return nil, nil, err
    }
    R = gr.Commit(k)
    return R, gr.Answer(x, k, gr.Challenge(R, msg)), nil
}

// Verify checks g^s = R y^H(R, m), with R a unit below P and s below Q.
func (gr Group) Verify(y *big.Int, msg []byte, R, s *big.Int) bool {
    if R.Sign() <= 0 || R.Cmp(gr.P) >= 0 || s.Sign() < 0 || s.Cmp(gr.Q) >= 0 {
        return false
    }
    return gr.Check(y, R, gr.Challenge(R, msg), s)
}
```

Mesaj özete $R$ ile birlikte girmelidir. Meydan okuma yalnızca $H(R)$ olsaydı, bir mesaj için bir imza her mesaj için bir imza olurdu. Kullanımdaki birçok şema özete $y$'yi de koyar, böylece bir imza tek bir anahtara ait olur.

## Bir sorguda ayrılan iki çalıştırma

$\mathcal{A}$, bir $\mathit{in}$ girdisi ve $h$ elemanlı bir $\mathcal{C}$ kümesinden $Q$ tane $h_1, \dots, h_Q$ değeri alan bir algoritma olsun. Ayrıca $\rho$ rastgele seçimlerini kullanır. $J \in \{0, 1, \dots, Q\}$ olan bir $(J, \mathit{out})$ ikilisi döndürür. $h_i$ değerlerini, özet fonksiyonunun bir taklitçinin sorgularına cevapları olarak, $J \ge 1$'i de taklidinin kullandığı sorgunun numarası olarak düşünün; $J = 0$ başarısızlık demektir. Şöyle tanımlayalım:
$$ \mathrm{acc} = \Pr[J \ge 1] , $$
burada $\mathit{in}$'in bir dağılımı vardır, $\rho$ düzgün dağılır, $h_i$ değerleri de düzgün dağılımlı ve bağımsızdır.

$F_{\mathcal{A}}$ çatallanma algoritması $\mathit{in}$'i alır. $\rho$'yu ve $h_1, \dots, h_Q$ değerlerini çeker ve $\mathcal{A}(\mathit{in}, h_1, \dots, h_Q; \rho)$ çalıştırmasından $(J, \mathit{out})$ elde eder. $J = 0$ ise başarısız olur. Aksi hâlde yeni $h'_J, \dots, h'_Q$ değerleri çeker ve
$$ \mathcal{A}(\mathit{in}, h_1, \dots, h_{J-1}, h'_J, \dots, h'_Q; \rho) $$
çalıştırmasından $(J', \mathit{out}')$ elde eder. $J' = J$ ve $h'_J \ne h_J$ ise $(\mathit{out}, \mathit{out}')$ çıktısıyla başarılı olur. İki çalıştırmanın rastgele seçimleri ve ilk $J - 1$ cevabı aynıdır, bu yüzden $J$'inci cevabın geldiği ana kadar aynı ilerlerler (@fig:dsig-forking). $\mathrm{frk}$, $F_{\mathcal{A}}$'nın başarılı olması olasılığı olsun.

::: figure fig:dsig-forking {fig=c9-dsig-forking width=0.86}
Çatallanma algoritmasının iki çalıştırması. Rastgele seçimleri ve $h_1, \dots, h_{J-1}$ cevapları ortaktır, bu yüzden taklidin kullandığı $(R, m)$ sorgusuna, yani $J$ sorgusuna kadar aynı ilerlerler. Orada farklı cevaplar, burada $5$ ve $9$ alırlar ve bundan sonra farklı olabilirler. İkisi de $J$ sorgusu üzerinde geçerli bir taklitle biterse $692$ ve $165$ cevapları bir doğru üzerindedir ve doğrunun $x = 123$ eğimi anahtardır.
:::

::: lemma lem:dsig-forking (Çatallanma lemması)
Yukarıdaki gösterimle şu sağlanır:
$$ \mathrm{frk} \ge \mathrm{acc} \left( \frac{\mathrm{acc}}{Q} - \frac{1}{h} \right) . $$ {#eq:dsig-forking}
:::

::: proof
$j \in \{1, \dots, Q\}$ değerini sabit tutun. $X = (\mathit{in}, \rho, h_1, \dots, h_{j-1})$ olsun ve $a_j(X)$, $X$ verildiğinde, geri kalan $h_j, \dots, h_Q$ değerleri üzerinden, $J = j$ olması olasılığı olsun. $a_j = \mathbb{E}[a_j(X)] = \Pr[J = j]$ alın; böylece $a_1 + \dots + a_Q = \mathrm{acc}$ olur.

$X$ verildiğinde iki çalıştırma, dağılımları aynı olan bağımsız ve düzgün dağılımlı $(h_j, \dots, h_Q)$ ve $(h'_j, \dots, h'_Q)$ değerlerini kullanır. Demek ki $a_j(X)^2$ olasılıkla birinci çalıştırma $J = j$ ve ikinci çalıştırma $J' = j$ verir. $h'_j$ değeri düzgün dağılır ve birinci çalıştırmadan bağımsızdır, bu yüzden $J = j$ ve $h'_j = h_j$ olmasının ortak olasılığı en çok $a_j(X)/h$'dir. Buradan şu çıkar:
$$ \Pr[J = J' = j, \; h'_j \ne h_j \mid X] \ge a_j(X)^2 - \frac{a_j(X)}{h} . $$
$X$ üzerinden beklenen değer alın. Konveks $t \mapsto t^2$ fonksiyonu için Jensen eşitsizliği (@thm:jensen) gereğince $\mathbb{E}[a_j(X)^2] \ge a_j^2$ olur. Farklı $j$'lerin olayları ayrıktır, bu yüzden şu elde edilir:
$$ \mathrm{frk} \ge \sum_{j=1}^{Q} a_j^2 - \frac{1}{h} \sum_{j=1}^{Q} a_j \ge \frac{1}{Q} \Big( \sum_{j=1}^{Q} a_j \Big)^2 - \frac{\mathrm{acc}}{h} = \frac{\mathrm{acc}^2}{Q} - \frac{\mathrm{acc}}{h} . $$
Ortadaki adım, $(a_1, \dots, a_Q)$ ve $(1, \dots, 1)$ vektörleri için Cauchy-Schwarz eşitsizliğidir (@thm:cauchy-schwarz).
:::

Sınır, $\mathrm{acc}$ değerinin karesinin $Q$'ya bölümüdür. Kare, saldırganı iki kez çalıştırıp iki çalıştırmanın da başarılı olmasını istemenin bedelidir. $Q = 1$ için lemma, Kısım 8.4'ün hile yapan bir ispatlayıcı için kullandığı $\varepsilon (\varepsilon - 1/h)$ sınırını verir (@exr:dsig-forking-one).

## Schnorr imzaları taklit edilemezdir

::: theorem thm:dsig-schnorr (Schnorr imzalarının güvenliği)
$H$'yi, değerleri $\mathbb{Z}/q\mathbb{Z}$ içinde düzgün dağılan bir rastgele kâhin olarak modelleyin. $\mathcal{A}$, Schnorr imzalarına karşı $H$'ye en çok $q_H$ sorgu ve $q_S$ imzalama sorgusu yapan ve $\varepsilon$ olasılıkla kazanan bir taklitçi olsun. $Q = q_H + 1$ ve
$$ \varepsilon' = \varepsilon - \frac{q_S (q_S + Q)}{q} . $$
alın. $\varepsilon' \ge 0$ ise, $\mathcal{A}$'yı iki kez çalıştıran ve düzgün dağılımlı bir $x$ için $y = g^x$'ten $x$'i en az $\varepsilon' (\varepsilon'/Q - 1/q)$ olasılıkla bulan bir $\mathcal{B}$ algoritması vardır.
:::

::: proof
Önce imzalama sorgularını $x$ olmadan, Kısım 8.4'ün simülasyonuyla cevaplarız. Kâhini bir tablo olarak tutun. Bir $m$ imzalama sorgusu için $e$ ve $s$'yi düzgün dağılımla çekin, $R = g^s y^{-e}$ alın ve tabloya $H(R, m) = e$ yazın; $(R, s)$ döndürün. Tablonun $(R, m)$'de zaten bir değeri olmadıkça bu, tam olarak $H(R, m) = e$ olan gerçek bir imzanın dağılımıdır. Her $R$ grupta düzgün dağılır ve tabloda $q_S + Q$'dan az kayıt vardır, bu yüzden bu durum her sorgu için $(q_S + Q)/q$'dan küçük bir olasılıkla olur. $q_S$ sorgu üzerinde bir birleşim sınırı (@thm:union-bound), simüle edilen oyunun gerçek oyundan en çok $q_S (q_S + Q)/q$ olasılıkla farklı olduğunu gösterir.

Şimdi lemmanın $\mathcal{A}'$ algoritmasını kurarız. Girdisi $\mathit{in} = y$'dir. $\mathcal{A}$'yı simüle edilen imzalayanla çalıştırır ve $\rho$ rastgele seçimlerini $\mathcal{A}$'nın rastgele seçimleri ve simülasyonun değerleri için kullanır. $H$'ye henüz tabloda olmayan bir noktada yapılan $i$'inci sorgu $h_i$ cevabını alır. $\mathcal{A}$, $(m, (R, s))$ döndürdüğünde, $\mathcal{A}$ sormadıysa $H(R, m)$'yi $\mathcal{A}'$ algoritması kendisi sorar; $Q = q_H + 1$ olmasının nedeni budur. Simülasyon başarısız olduysa, $m$ bir imzalama sorgusuysa ya da taklit geçerli değilse $J = 0$ döndürür. Aksi hâlde $H(R, m)$ simülasyon tarafından konmamıştır, çünkü $m$ hiçbir zaman imzalanmamıştır; bu yüzden bir $h_J$'dir. O zaman $\mathcal{A}'$, $J$'yi ve $\mathit{out} = (R, s, h_J)$'yi döndürür. Simüle edilen oyunda $\mathcal{A}$ en az $\varepsilon'$ olasılıkla kazanır, bu yüzden $\mathrm{acc} \ge \varepsilon'$ olur.

$\mathcal{B}$ algoritması $F_{\mathcal{A}'}$ çatallanma algoritmasını $y$ üzerinde çalıştırır. $(R, s, h_J)$ ve $(R', s', h'_J)$ çıktılarıyla başarılı olduğunu varsayalım. $J$ sorgusuna kadar iki çalıştırma aynı değerleri görür, bu yüzden aynı $J$ sorgusunu yaparlar ve $(R', m') = (R, m)$ olur. İki taklit de geçerlidir: $h_J \ne h'_J$ olmak üzere $g^s = R \, y^{h_J}$ ve $g^{s'} = R \, y^{h'_J}$ sağlanır. $\mathcal{B}$, $x$'i @eq:dsig-extract ile bulur. $0 \le \varepsilon' < Q/q$ ise sınır en çok 0'dır ve ispatlanacak bir şey yoktur. Aksi hâlde $h = q$ ile lemma sınırı verir, çünkü $t \ge Q/(2q)$ için $t (t/Q - 1/q)$, $t$ ile birlikte artar.
:::

Kayıp büyüktür. $q_H = 2^{60}$ sorgu yapan ve $\varepsilon = 2^{-20}$ olan bir taklitçi, logaritmayı bulmak için yalnızca yaklaşık $\varepsilon^2/q_H = 2^{-100}$ olasılık verir. Demek ki teorem, parametreleri için bir kılavuzdan çok, şemanın biçimi hakkında bir ifadedir. Grubunun mertebesi yaklaşık $2^{256}$ olan iyi bir eliptik eğride bilinen en iyi saldırılar, Bölüm 6'nın genel saldırılarıdır. Bunlar yaklaşık $2^{128}$ adım gerektirir ve parametreler onlara göre seçilir.

::: check chk:dsig-forking
1. Bir imzalayan meydan okuma olarak, mesaj olmadan, $H(R)$ kullanıyor. Bir imzadan yeni bir mesaj için bir imza taklit edin.
2. @lem:dsig-forking içinde $Q = 10$, $h = 1019$ ve $\mathrm{acc} = 0.5$ alın. Lemma $\mathrm{frk}$ için hangi sınırı verir?
3. @thm:dsig-schnorr ispatında simüle edilen imzalayan kâhine yalnızca sormak yerine onu neden programlamalıdır?
:::
