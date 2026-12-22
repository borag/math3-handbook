---
title: "Kompakt operatörler ve Fredholm alternatifi"
source: content/N7-functional-analysis/09-compact-fredholm/index.md
source_hash: "516e3fd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, şu integral denklemini
$$ f(x) - \lambda \int_0^1 x y \, f(y) \, dy = 1 \qquad (0 \le x \le 1) $$
@ex:cmap-fredholm örneğinde çözdü. Her $\lambda \ne 3$ için denklemin tek bir sürekli çözümü vardır: $f(x) = 1 + 3 \lambda x / (2 (3 - \lambda))$. Neumann serisi onu yalnızca $|\lambda| < 3$ için bulur. @fig:fred-opening içindeki resim $f(1)$ değerini $\lambda$'ya karşı gösteriyor. Bu değerin $\lambda = 3$'te bir kutbu vardır ve öteki bütün noktalarda sonludur. $\lambda = 3$'te denklemin çözümü yoktur.

::: figure fig:fred-opening {fig=n7-fred-opening width=0.95}
Çözümün $f(1) = 1 + 3 \lambda / (2 (3 - \lambda))$ değeri, $\lambda$'ya karşı. Boyalı şerit, Neumann serisinin yakınsadığı $|\lambda| < 3$ aralığıdır. Çözüm bu aralığın iki yanında da vardır ve yalnızca $\lambda = 3$ noktası dışarıda kalır.
:::

Kare bir doğrusal denklem sistemi de aynı biçimde davranır. Ya her sağ yan için tek bir çözümü vardır ya da homojen sistemin sıfırdan farklı bir çözümü vardır. Fredholm 1903'te, sürekli çekirdekli integral denklemlerinin bu kurala uyduğunu gösterdi. Riesz 1918'de bunun nedenini buldu: integral operatörü kompakttır. Bu bölüm, kuralı bir Banach uzayı üzerindeki her kompakt operatör için ispatlar, kompakt bir operatörün spektrumunu betimler ve bir denklemin eksiğini bir Fredholm operatörünün indeksiyle sayar. Kompaktlık, Schauder teoremiyle, doğrusal olmayan dönüşümlerin sabit noktalarını da verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu ranklı çekirdeği olan integral denklemlerini çözmek ve hangi $\lambda$ için çözümleri olduğuna karar vermek;
- bir operatörün kompakt olup olmadığına, sonlu ranklı yaklaşımlarla, dizilerle ya da zayıf yakınsamayla karar vermek;
- kompakt bir operatörün Banach uzayı eşleniğinin kompakt olduğunu ispatlamak;
- kompakt $T$ ve $z \ne 0$ için $z - T$'nin Riesz teorisini ve Fredholm alternatifini ispatlamak;
- kompakt bir operatörün spektrumunu bulmak ve onu bir integral operatörü için sayısal olarak hesaplamak;
- bir Fredholm operatörünün indeksini hesaplamak ve indeksin kompakt pertürbasyonlar altındaki kararlılığını kullanmak;
- Schauder sabit nokta teoremini ispatlamak ve onunla doğrusal olmayan integral denklemlerini ve diferansiyel denklemleri çözmek.

## Ön koşullar

N3'ten kompakt operatörler (@def:asc-compact-operator, @thm:asc-integral-operator, @prop:asc-compact-limit) ve Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli) gerekir. Riesz lemması (@thm:nsp-riesz-lemma, @cor:nsp-compact-ball) ve Brouwer sabit nokta teoremi (@thm:cmap-brouwer) de gerekir. Bu kitaptan Bölüm 3'ün $V$, $K$, $S$, $S^*$ ve $M$ operatörleri ile Bölüm 4 ve 5'in sıfırlayanları ve tümleyenleri (@prop:hahn-distance, @prop:hahn-finite-complemented, @thm:omap-bounded-inverse) gerekir. Bölüm 7'den zayıf yakınsama, Bölüm 8'den eşlenikler ve spektrum (@def:sptr-banach-adjoint, @def:sptr-spectrum) da gerekir.

$\mathbb{K}$ skaler cismi $\mathbb{R}$ ya da $\mathbb{C}$'dir. Kısım 9.6, Bölüm 8'in spektrum için yaptığı gibi, karmaşık skalerler alır. Karmaşık skalerler için, Bölüm 4'ün kullandığımız sonuçları @thm:hahn-complex gereğince geçerlidir. Bu bölümde $X$ ve $Y$ Banach uzaylarıdır, $T$ kompakt bir operatördür ve $T'$ onun Banach uzayı eşleniğidir. $A$ harfi çekirdeği $x y$ olan operatörü, $K$ ise telin, çekirdeği $\min(x, y) - x y$ olan operatörünü gösterir.
