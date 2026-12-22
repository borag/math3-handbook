---
title: "D1 ve D2'de bölüntüler ve tablolar"
source: content/A8-representations-of-finite-groups/09-young-tableaux/08-ytab-link-d2.md
source_hash: "5957584f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## D1 ve D2'de bölüntüler ve tablolar {#sec:ytab-d2-link link=D2}

Bu kısım bölümü D2'ye bağlar; kitabın geri kalanı bu kısma dayanmaz.

$S_n$'nin indirgenemez karakterleri $n$'nin bölüntüleriyle indislenir. D1, Kısım 7.5'te bu bölüntüleri Euler'in $\sum_n p(n)x^n = \prod_{k \ge 1}(1 - x^k)^{-1}$ çarpımıyla sayar. Demek ki $S_n$'nin $p(n)$ indirgenemez karakteri vardır ve $p(4) = 5$, $p(5) = 7$, $p(6) = 11$ değerleri Bölüm 8'deki karakter tablolarının büyüklüklerini verir.

@def:ytab-kostka tanımındaki doldurmalar, @def:lgv-semistandard-tableau tanımındaki, içeriği $\mu$ olan yarı standart tablolardır. D2, şekli $\lambda$ olan ve elemanları en çok $m$ olan bütün yarı standart tabloları @thm:lgv-tableau-count teoremindeki determinantla sayar. Bunları içeriklerine göre ayırmak bu sayımı inceltir ve bölüntü olan içerikler Kostka sayılarını verir. $\lambda = (2, 1)$ ve $m = 2$ için D2'nin iki tablosunun içerikleri $(2, 1)$ ve $(1, 2)$'dir ve $K_{(2, 1)(2, 1)} = 1$'dir.

Robinson-Schensted karşılıklılığı @prop:ytab-sum-squares önermesini birebir örten bir eşlemeye dönüştürür [@sagan2001, Bölüm 3]. Bir $\sigma$ permütasyonunu $\sigma(1)\sigma(2)\cdots\sigma(n)$ kelimesi olarak okuyun ve harflerini birer birer bir $P$ tablosuna yerleştirin. $x$'i bir satıra yerleştirmek için $x$'i, $x$'ten büyük olan en küçük elemanın yerine koyun ve o elemanı sonraki satıra yerleştirin. $x$'ten büyük bir eleman yoksa $x$'i satırın sonuna koyun. İkinci bir $Q$ tablosu, her adımın hangi kutuda bittiğini kaydeder. O zaman $\sigma \mapsto (P, Q)$, $S_n$'den, aynı şekle sahip standart tablo ikilileri üzerine birebir örten bir dönüşümdür. Schensted, $P$'nin birinci satırının, $\sigma$'nın en uzun artan alt dizisi kadar uzun olduğunu gösterdi. Knuth, dönüşümü elemanları negatif olmayan tam sayılar olan matrislere ve yarı standart tablo ikililerine genişletti [@sagan2001, Bölüm 4]. Young kuralı gereğince $\langle \xi^\mu, \xi^\nu \rangle = \sum_\lambda K_{\lambda\mu}K_{\lambda\nu}$'dür ve @prop:symr-gram gereğince bu, satır toplamları $\mu$ ve sütun toplamları $\nu$ olan matrislerin sayısıdır. Knuth'un dönüşümü bu eşitliği birebir örten bir eşlemeyle ispatlar.

@prop:ytab-sum-squares gereğince $\lambda \vdash n$ için $(f^\lambda)^2/n!$ sayıları, $n$'nin bölüntüleri üzerinde bir ölçünün, Plancherel ölçüsünün, olasılıklarıdır. Bu ölçü, düzgün dağılımlı rastgele bir $\sigma$ için $P$'nin şeklinin dağılımıdır. Vershik ve Kerov [@vershik1977] ve aynı zamanda Logan ve Shepp [@logan1977] büyük bir rastgele diyagramın biçimini buldu. Diyagramı, kenarı $\sqrt{2}$ olan kutularla çizin ve $(1, 1)$ kutusunun dış köşesi başlangıç noktasında, diyagram da $v = |u|$ doğrularının üstünde olacak biçimde $45$ derece döndürün. $\sqrt{n}$'ye bölerek küçültün. O zaman üst kenar şu eğriye yakınsar:
$$ \Omega(u) = \frac{2}{\pi}\Big(u\arcsin\frac{u}{2} + \sqrt{4 - u^2}\Big) \quad (|u| \le 2), \qquad \Omega(u) = |u| \quad (|u| > 2) . $$
@fig:ytab-limit-shape, büyüklüğü $1000$ olan rastgele bir diyagramı bu eğriyle karşılaştırır. Birinci satırın uzunluğu $2\sqrt{n}$'ye yakındır; rastgele bir permütasyonun en uzun artan alt dizisinin uzunluğu da öyledir.

::: figure fig:ytab-limit-shape {fig=a8-ytab-limit-shape width=0.95}
$1000$ sayının rastgele bir permütasyonu için $P$'nin, metindeki gibi döndürülmüş ve küçültülmüş şekli ile Vershik, Kerov, Logan ve Shepp'in $\Omega$ limit eğrisi. Diyagramın kenarı eğriye yakın kalır.
:::
