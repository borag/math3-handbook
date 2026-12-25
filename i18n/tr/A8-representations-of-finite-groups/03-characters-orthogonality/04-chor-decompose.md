---
title: "Temsilleri ayrıştırma"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/04-chor-decompose.md
source_hash: "db15e522"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:chor-multiplicity ile bir ayrışım bir hesaba dönüşür: indirgenemez karakterlerle iç çarpımları alın. Bu kısım bunu $S_4$'ün etkileri için, Kısım 3.1'in sınıfları ve büyüklükleriyle yapar.

## $S_4$'ün beş indirgenemez karakteri

$S_4$ grubunun iki doğrusal karakteri $1$ ve $\operatorname{sgn}$ vardır. @exr:rgal-lift-s4 alıştırmasındaki $S_4 \to S_3$ dönüşümü, üçgenin düzlemini derecesi $2$ olan bir $\chi_2$ karakterine yükseltir. Standart temsil $\chi_3$'ü verir; bunun $\operatorname{sgn}$ ile çarpımı ise $\chi_3' = \operatorname{sgn} \cdot \chi_3$ karakterini verir.

| sınıf | $1$ | $(1\ 2)$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4)$ |
|---|---|---|---|---|---|
| büyüklük | $1$ | $6$ | $3$ | $8$ | $6$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\operatorname{sgn}$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |
| $\chi_2$ | $2$ | $0$ | $2$ | $-1$ | $0$ |
| $\chi_3$ | $3$ | $1$ | $-1$ | $0$ | $-1$ |
| $\chi_3'$ | $3$ | $-1$ | $-1$ | $0$ | $1$ |

Her satırın normu $1$'dir. Örneğin $\langle \chi_2, \chi_2 \rangle = \frac{1}{24}(4 + 0 + 3 \cdot 4 + 8 \cdot 1 + 0) = 1$ olur. Demek ki @thm:chor-irreducibility gereğince beşi de indirgenemezdir; ikişer ikişer farklıdırlar, bu yüzden beş temsilin hiçbir ikisi denk değildir. Aşağıdaki @cor:chor-regular, $S_4$'ün başka indirgenemez temsili olmadığını gösterir. Küpün dönmeleri $S_4$'tür (@sec:rgal-examples) ve $\mathbb{R}^3$ üzerinde $3, -1, -1, 0, 1$ izleriyle etki eder. Demek ki bu etkinin karakteri $\chi_3$ değil, $\chi_3'$ karakteridir.

## Noktalar, ayrıtlar ve yüzler

Dört nokta üzerinde $\pi = 4, 2, 0, 1, 0$'dır. O zaman $\langle \pi, \pi \rangle = \frac{1}{24}(16 + 6 \cdot 4 + 0 + 8 \cdot 1 + 0) = 2$ olur, dolayısıyla $\pi$ iki indirgenemez karakterin toplamıdır ve $\pi = 1 + \chi_3$'tür.

$S_4$ grubu, köşeleri $1, 2, 3, 4$ olan düzgün bir dörtyüzlünün bütün simetrilerinin de grubudur. Altı $\{i, j\}$ ayrıtı üzerinde etki eder. $(1\ 2)$ transpozisyonu $\{1, 2\}$ ve $\{3, 4\}$ ayrıtlarını sabit bırakır; $(1\ 2)(3\ 4)$ de aynısını yapar. Bir $3$-devir ya da bir $4$-devir hiçbir ayrıtı sabit bırakmaz. Demek ki ayrıt karakteri $\varepsilon = 6, 2, 2, 0, 0$'dır ve
$$ \langle \varepsilon, \varepsilon \rangle = \tfrac{1}{24}(36 + 6 \cdot 4 + 3 \cdot 4) = 3. $$
Demek ki $\varepsilon$, üç farklı indirgenemez karakterin toplamıdır. Tablonun satırlarıyla iç çarpımları $1, 0, 1, 1, 0$'dır. Örneğin $\langle \varepsilon, \chi_2 \rangle = \frac{1}{24}(12 + 0 + 3 \cdot 2 \cdot 2 + 0 + 0) = 1$'dir. Demek ki $\varepsilon = 1 + \chi_2 + \chi_3$ olur ve boyutlar uyuşur: $6 = 1 + 2 + 3$.

Üç parça, ayrıtlar üzerindeki fonksiyonların $\mathbb{C}^6$ uzayında görülebilir (@fig:chor-decompose). $f$, noktalar üzerinde bir fonksiyon olmak üzere $F(\{i, j\}) = f(i) + f(j)$ fonksiyonları $\mathbb{C}^4 = 1 + \chi_3$'ün bir kopyasını oluşturur. Karşılıklı ayrıtlarda eşit değerler alan fonksiyonlar, üç karşılıklı ayrıt çifti üzerindeki permütasyon temsilinin bir kopyasını oluşturur; bunun karakteri $3, 1, 3, 0, 1 = 1 + \chi_2$'dir. İki kopyanın kesişimi sabit fonksiyonlardır ve $4 + 3 - 1 = 6$ olur.

::: figure fig:chor-decompose {fig=a8-chor-decompose width=0.95}
Bir dörtyüzlünün altı ayrıtı üzerindeki fonksiyonlar $1 + 2 + 3$ olarak ayrışır. Solda: sabit bir fonksiyon. Ortada: karşılıklı ayrıtlarda eşit değerler alan ve toplamı $0$ olan, $\chi_2$ parçasından bir fonksiyon. Sağda: $f = (1, 1, -1, -1)$ için, $\chi_3$ parçasından $\{i, j\} \mapsto f(i) + f(j)$ fonksiyonu. Ayrıtların üstündeki sayılar değerlerdir.
:::

Küpün dönmeleri onun üç karşılıklı yüz çiftini permüte eder. $S_4$ ile izomorfizma altında beş sınıf, birim eleman, ayrıt eksenleri etrafındaki yarım dönüşler, yüz eksenleri etrafındaki yarım dönüşler, üçte birlik dönüşler ve çeyrek dönüşlerdir. Bir ayrıt ekseni, karşılıklı iki ayrıtın orta noktalarını birleştirir. Bu sınıfların elemanları sırasıyla $3, 1, 3, 0, 1$ yüz çiftini sabit bırakır. Bu, yine $1 + \chi_2$ karakteridir. Yüz çiftleri üzerindeki etkinin çekirdeği $1$ ile yüz eksenleri etrafındaki üç yarım dönüşten oluşur; demek ki etki, @exr:rgal-lift-s4 alıştırmasındaki gibi, çekirdeği $V_4$ olan bir $S_4 \to S_3$ dönüşümüdür.

Kısım 3.2'nin kareleri de aynı yolla ayrışır. $S_3$ için düzlemin $3, 1, 0$ simetrik karesinin $1$, $\operatorname{sgn}$ ve düzlemle iç çarpımları $1, 0, 1$'dir, dolayısıyla $1 + \chi$'dir. $S_3$'ün dönmeler ve yansımalarla etki ettiği koordinatlarda değişmez doğruyu $x^2 + y^2$ gerer. $S_4$ için standart temsilin $6, 2, 2, 0, 0$ simetrik karesi, $1 + \chi_2 + \chi_3$ ayrıt karakteridir. $3, -1, -1, 0, 1$ dış karesi ise $\chi_3'$ karakteridir.

Bir grup kendi üzerinde eşleme ile de etki eder: $g \cdot x = gxg^{-1}$. $g$ elemanı, $x$ ile değişmeli olduğunda $x$'i sabit bırakır; bu yüzden bu $\kappa$ permütasyon karakteri $g \mapsto |C_G(g)|$, yani merkezleyenin mertebesidir. $S_3$ için $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının sınıfları üzerinde $6, 2, 3$'tür. O zaman
$$ \langle \kappa, 1 \rangle = \tfrac{1}{6}(6 + 6 + 6) = 3, \quad \langle \kappa, \operatorname{sgn} \rangle = \tfrac{1}{6}(6 - 6 + 6) = 1, \quad \langle \kappa, \chi \rangle = \tfrac{1}{6}(12 + 0 - 6) = 1, $$
dolayısıyla $\kappa = 3 \cdot 1 + \operatorname{sgn} + \chi$ olur ve derecesi $3 + 1 + 2 = 6$'dır. Yörüngeler bunu açıklar. Her yörünge bir sınıftır ve kendi permütasyon temsilini verir. $\{1\}$ sınıfı $1$'i verir. Yansımaların, elemanlarının yerlerini değiştirdiği $\{r, r^2\}$ sınıfı $1 + \operatorname{sgn}$'yi verir. Üç yansıma üç nokta gibi permüte edilir, bu yüzden $1 + \chi$'yi verir.

## Düzenli karakter

::: corollary cor:chor-regular (Düzenli karakter)
$\chi_{\mathrm{reg}}$, düzenli temsilin karakteri olsun. Her indirgenemez $\chi$ karakteri için $\langle \chi_{\mathrm{reg}}, \chi \rangle = \chi(1)$ olur. Demek ki $\operatorname{Irr}(G)$ sonludur, $\chi_{\mathrm{reg}} = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)\chi$ ve $|G| = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)^2$ olur.
:::

::: proof
$1$'de $|G|$, başka her yerde $0$ olan bu karaktere **düzenli karakter** (regular character) denir (Kısım 3.1). Demek ki $\langle \chi_{\mathrm{reg}}, \chi \rangle = \frac{1}{|G|}|G|\overline{\chi(1)} = \chi(1)$ olur. @cor:chor-multiplicity gereğince her indirgenemez temsil, düzenli temsilde $\chi(1) \ge 1$ kez geçer. Derecesi $|G|$ olan bir temsilin en çok $|G|$ indirgenemez toplam terimi vardır, bu yüzden indirgenemez karakterlerin sayısı sonludur. Ayrışım $\chi_{\mathrm{reg}} = \sum_\chi \chi(1)\chi$ verir; bunun $1$'deki değeri de $|G| = \sum_\chi \chi(1)^2$ verir.
:::

::: lean cor:chor-regular
:::

$S_4$ için $1 + 1 + 4 + 9 + 9 = 24$ olur. Demek ki tablonun beş karakteri $\operatorname{Irr}(S_4)$'ün tamamıdır: altıncı bir karakter toplama en az $1$ eklerdi. A6, @thm:artw-sum-of-squares aynı toplamı $\mathbb{C}[G]$'nin yapısından vermişti. Burada toplam, tek bir iç çarpımdan çıkar.

## Kesin hesap

@prop:chor-basic gereğince bir karakterin değerleri $\mathbb{Q}(\zeta_m)$ içindedir; burada $m$, $G$'nin üssü ve $\zeta_m = e^{2\pi i/m}$'dir. `examples/A8/characters` paketi böyle bir değeri, $\zeta_m$'nin derecesi $m$'den küçük, rasyonel katsayılı bir polinomu olarak saklar ve iki değeri, $\Phi_m$ siklotomik polinomuna bölümlerinden kalanlarla karşılaştırır. Bu polinom $\mathbb{Q}$ üzerinde indirgenemezdir. A4, Bölüm 6 bunu $m$ bir asal kuvvet iken, A5, Bölüm 7 ise her $m$ için ispatlar. Demek ki iki değer ancak ve ancak kalanları eşit ise eşittir. Karmaşık eşlenik alma, $\zeta_m^k$'yi $\zeta_m^{-k}$'ye gönderir.

::: algorithm alg:chor-inner (Sınıf fonksiyonlarının iç çarpımı)
Girdi: $G$'nin sınıfları ile büyüklükleri ve değerleri $\mathbb{Q}(\zeta_m)$ içinde olan $\varphi$, $\psi$ sınıf fonksiyonları. Çıktı: $\langle \varphi, \psi \rangle$.

1. $s = 0$ ile başlayın.
2. Her $C$ sınıfı için $s$'ye $|C|\,\varphi(C)\overline{\psi(C)}$ ekleyin.
3. $s/|G|$ döndürün.
:::

```go file=examples/A8/characters/characters.go region=inner
m := phi[0].M
s := Int(m, 0)
for c, size := range cl.Size {
    s = s.Add(phi[c].Mul(psi[c].Conj()).Scale(big.NewRat(int64(size), 1)))
}
return s.Scale(big.NewRat(1, int64(len(cl.G.Elems))))
```

::: algorithm alg:chor-decompose (Bir karakteri ayrıştırma)
Girdi: bir $\chi$ karakteri ve indirgenemez karakterlerin bir $\psi_1, \dots, \psi_k$ listesi. Çıktı: $a_i = \langle \chi, \psi_i \rangle$ katlılıkları ya da başarısızlık.

1. Her $i$ için $a_i$'yi @alg:chor-inner ile hesaplayın. $a_i$, $0$'dan büyük ya da $0$'a eşit bir tam sayı değilse başarısızlık bildirin.
2. $\chi - \sum_i a_i\psi_i$, $0$ değilse başarısızlık bildirin, çünkü o zaman listede $\chi$'nin bir indirgenemez karakteri eksiktir.
3. $a_1, \dots, a_k$ döndürün.
:::

```go file=examples/A8/characters/characters.go region=decompose
mult := make([]int64, len(irr))
rest := append([]Cyc(nil), chi...)
for i, psi := range irr {
    r, ok := Inner(cl, chi, psi).Rational()
    if !ok || !r.IsInt() || r.Sign() < 0 {
        return nil, false
    }
    mult[i] = r.Num().Int64()
    for c := range rest {
        rest[c] = rest[c].Sub(psi[c].Scale(r))
    }
}
for _, v := range rest {
    if !Equal(v, Int(v.M, 0)) {
        return mult, false
    }
}
return mult, true
```

Testler $S_4$'ü, $4$ noktasının, $6$ ayrıtının ve çiftlere $3$ ayrılışının permütasyonları olarak kurar ve sınıfları hesaplar. Tablonun beş karakterinin ortonormal olduğunu, ayrıtların $1, 0, 1, 1, 0$ katlılıklarını ve düzenli karakterin $1, 1, 2, 3, 3$ verdiğini kontrol eder. $A_4$ ve $C_4$'ün, değerleri $\mathbb{Q}(\zeta_3)$ ve $\mathbb{Q}(i)$ içinde olan karakterlerini de kontrol eder.

::: check chk:chor-decompose
1. $S_4$'ün, $\{1, 2, 3, 4\}$ kümesinin iki çifte üç ayrılışı üzerindeki permütasyon karakterini ayrıştırın.
2. Neden her $\chi$ karakteri için $\langle \chi, \chi \rangle$ bir tam sayı olmak zorundadır?
3. Bir grubun indirgenemez dereceleri $1, 1, 1, 3$'tür. Grubun mertebesi nedir?
:::
