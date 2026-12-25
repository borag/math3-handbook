---
title: "Bölüntüler ve sınıflar"
source: content/A8-representations-of-finite-groups/08-symmetric-group/01-symr-opening.md
source_hash: "d6bf25a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$'nin bir bölüntüsü, $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_k$ ve $\lambda_1 + \dots + \lambda_k = n$ olan pozitif tam sayıların bir $\lambda = (\lambda_1, \lambda_2, \dots, \lambda_k)$ listesidir. $\lambda_i$'ler $\lambda$'nın parçalarıdır. Yinelenen parçaları bir üsle yazarız, yani $(2, 1^3) = (2, 1, 1, 1)$'dir; $i > k$ için de $\lambda_i = 0$ alırız. Bir permütasyonun devir tipi $n$'nin bir bölüntüsüdür (A3, @def:alt-cycle-type). A3, @thm:alt-conjugacy gereğince iki permütasyon ancak ve ancak devir tipleri aynı ise eşleniktir. Demek ki $S_n$'nin sınıfları $n$'nin bölüntüleriyle eşleşir.

## Karakterlerin sayısı

::: proposition prop:symr-class-count ($S_n$'nin karakterlerini sayma) {lean="none: the proof needs that the number of irreducible characters is the number of classes, which Mathlib does not have, and is left to a later pass"}
$S_n$'nin indirgenemez karakterlerinin sayısı, $n$'nin bölüntülerinin $p(n)$ sayısıdır.
:::

::: proof
@cor:chor-sum-squares gereğince indirgenemez karakterlerin sayısı sınıfların sayısıdır. A3, @thm:alt-conjugacy gereğince sınıflar $n$'nin bölüntüleriyle eşleşir.
:::

$n = 1, \dots, 10$ için $p(n)$ sayıları $1, 2, 3, 5, 7, 11, 15, 22, 30$ ve $42$'dir. Örneğin $5$'in $7$ bölüntüsü $(5)$, $(4, 1)$, $(3, 2)$, $(3, 1, 1)$, $(2, 2, 1)$, $(2, 1^3)$ ve $(1^5)$'tir. Bu sayılar hızlı büyür: $p(20) = 627$ ve $p(30) = 5604$'tür (@fig:symr-partitions). Bulunma sırasına göre bir ad listesi bu büyüklükte işe yaramaz.

::: figure fig:symr-partitions {fig=a8-symr-partitions width=0.95}
$n = 1, \dots, 30$ için $n$'nin bölüntülerinin $p(n)$ sayısı, logaritmik ölçekte. Noktalar $p(1) = 1$'den $p(30) = 5604$'e yükselir. Her nokta $S_n$'nin sınıflarının sayısıdır, dolayısıyla indirgenemez karakterlerinin sayısıdır.
:::

## Merkezleyenler

$k = 1, \dots, n$ için $\lambda$'nın $k$'ye eşit $m_k$ parçası olsun. Şunu koyalım:
$$ z_\lambda = \prod_{k \ge 1} k^{m_k}\, m_k! . $$
Örneğin $z_{(2, 2, 1)} = 2^2 \cdot 2! \cdot 1^1 \cdot 1! = 8$'dir.

::: proposition prop:symr-centralizer-order (Bir merkezleyenin mertebesi)
$\sigma \in S_n$'nin devir tipi $\lambda$ olsun. O zaman $|C_{S_n}(\sigma)| = z_\lambda$'dır ve $\sigma$'nın sınıfında $n!/z_\lambda$ eleman vardır.
:::

::: proof
$\tau \in S_n$ için $\tau\sigma\tau^{-1}$ permütasyonunun devirleri, $\sigma$'nın her $(a_1\ a_2\ \dots\ a_k)$ devri için $(\tau a_1\ \tau a_2\ \dots\ \tau a_k)$'dir. Demek ki $\tau$ ancak ve ancak $\sigma$'nın her devrini, devirli sırasıyla birlikte, $\sigma$'nın aynı uzunluktaki bir devri üzerine götürüyorsa $\sigma$ ile değişmelidir. Böyle bir $\tau$ vermek için, her $k$ için uzunluğu $k$ olan $m_k$ devrin bir permütasyonunu, bu devirlerin her biri için de ilk elemanının hedef devirdeki görüntüsünü seçin. Bu seçimler serbesttir ve $\tau$'yu belirler. Demek ki bunlardan $\prod_k m_k!\, k^{m_k}$ tane vardır. Sınıfın büyüklüğü yörünge-sabitleyen teoreminden çıkar (A3, @thm:act-orbit-stabilizer).
:::

::: lean prop:symr-centralizer-order
:::

Bu, A3, @prop:alt-class-size ile uyuşur. $S_n$'nin sınıfları grubu doldurur, dolayısıyla
$$ \sum_{\lambda} \frac{1}{z_\lambda} = 1 , $$
olur; toplam $n$'nin bölüntüleri üzerinden alınır. $S_n$ üzerindeki $\varphi$ ve $\psi$ sınıf fonksiyonları için, devir tipi $\lambda$ olan bir permütasyondaki değeri $\varphi(\lambda)$ ile gösterelim. O zaman Bölüm 3'ün iç çarpımı şudur:
$$ \langle \varphi, \psi \rangle = \sum_{\lambda} \frac{\varphi(\lambda)\overline{\psi(\lambda)}}{z_\lambda} . $$

::: algorithm alg:symr-classes ($S_n$'nin sınıfları)
Girdi: bir $n \ge 1$ tam sayısı. Çıktı: $n$'nin bölüntüleri, $z_\lambda$ ve $n!/z_\lambda$ sınıf büyüklüğüyle birlikte.

1. $n$'nin bölüntülerini azalan sözlük sırasında listeleyin: ilk $k$ parçasını $n$'den $1$'e doğru inerek seçin ve onu, $n - k$'nin bütün parçaları en çok $k$ olan bölüntüleriyle sürdürün.
2. Her $\lambda$ bölüntüsü için, her $k$ parça büyüklüğünde $k \cdot 1, k \cdot 2, \dots, k \cdot m_k$ sayılarını çarpın. Bu, $z_\lambda$'yı verir.
3. Her $\lambda$'yı $z_\lambda$ ve $n!/z_\lambda$ ile birlikte döndürün.
:::

```go file=examples/A8/symmetric/symmetric.go region=classes
fact := new(big.Int).MulRange(1, int64(n))
var out []Class
for _, rho := range Partitions(n) {
    z := Centralizer(rho)
    out = append(out, Class{rho, z, new(big.Int).Quo(fact, z)})
}
```

$n = 5$ için sınıf büyüklükleri, yukarıdaki listenin $(5)$'ten $(1^5)$'e okunan sırasıyla, $24, 30, 20, 20, 15, 10$ ve $1$'dir. Toplamları $120$'dir.

## Young diyagramları

::: definition def:symr-young-diagram (Young diyagramı)
$\lambda$, $n$'nin $k$ parçalı bir bölüntüsü olsun. $1 \le i \le k$ ve $1 \le j \le \lambda_i$ olan $(i, j)$ kutularının kümesine $\lambda$'nın **Young diyagramı** (Young diagram) denir. Onu, $i$ satırında $\lambda_i$ kutu olacak, satırlar yukarıdan aşağıya sıralanacak ve bütün satırlar aynı sütunda başlayacak biçimde çizeriz.
:::

::: lean def:symr-young-diagram
:::

Diyagramın $j$ sütununda $\lambda'_j = |\{i : \lambda_i \ge j\}|$ kutu vardır. Bu sütun uzunlukları $n$'nin $\lambda'$ eşlenik bölüntüsünü oluşturur ve $\lambda'$'nın diyagramı, $\lambda$'nın diyagramının köşegenine göre yansımasıdır. Örneğin $(3, 1, 1)' = (3, 1, 1)$ ve $(3, 2)' = (2, 2, 1)$'dir. İki kez yansıtmak diyagramı geri verdiğinden $\lambda'' = \lambda$'dır. Çoğu zaman bir bölüntüyü diyagramıyla özdeşleştiririz.

Bölümün geri kalanı her $\lambda$ bölüntüsüne bir $\chi^\lambda$ indirgenemez karakteri bağlar. $S_3$ ve $S_4$ için, @sec:symr-characters kısmının ispatladığı sonuç şudur. $S_3$ için $\chi^{(3)} = 1$, $\chi^{(1^3)} = \operatorname{sgn}$'dir ve $\chi^{(2, 1)}$, derecesi $2$ olan $2, 0, -1$ karakteridir. $S_4$ için, @sec:ctab-opening kısmının adlarıyla,
$$ \chi^{(4)} = 1, \quad \chi^{(3, 1)} = \chi_3, \quad \chi^{(2, 2)} = \chi_2, \quad \chi^{(2, 1, 1)} = \chi_3', \quad \chi^{(1^4)} = \operatorname{sgn} . $$
Bu karakterlerin $1, 3, 2, 3, 1$ dereceleri, diyagramı $1, 2, 3, 4$ ile, satırlar ve sütunlar artacak biçimde doldurma yollarının sayılarıdır. Bu bir rastlantı değildir; Bölüm 9 bunu ispatlar.

::: check chk:symr-opening
1. $6$'nın $11$ bölüntüsünü listeleyin ve her devir tipinden bir permütasyon verin.
2. $z_{(3, 1^3)}$'ü ve $(1\ 2\ 3)$'ün $S_6$'daki sınıfının büyüklüğünü hesaplayın.
3. $(4, 2, 1)$'in eşleniğini bulun.
:::
