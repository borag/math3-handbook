---
title: "Kodlar ve tasarımların varlığı"
source: content/D5-coding-theory/11-assmus-mattson/07-asm-limits.md
source_hash: "4de34f8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar bir kod bir tasarım verdi. Tersine, bir tasarım bir kod verir ve bu kodun ağırlıkları tasarımın var olmadığını gösterebilir.

## Mertebesi 10 olan düzlem

Mertebesi $m \ge 2$ olan bir projektif düzlem, bir $S(2, m + 1, m^2 + m + 1)$ Steiner sistemidir. Bir asal kuvveti olan $m$ için bir tane vardır: noktaları ve blokları, $\mathbb{F}_m^3$'ün boyutu 1 ve 2 olan alt uzaylarıdır. Bölünebilme koşulları her $m$ için sağlanır, çünkü $\lambda_1 = m + 1$ ve $b = m^2 + m + 1$'dir. Demek ki mertebesi 6 ve 10 olan düzlemlere izin verirler. R. H. Bruck ve H. J. Ryser 1949'da 6 mertebesini dışladı [@bruck1949]. Argümanları 10 mertebesini dışlamaz.

Mertebesi 10 olan bir düzlemin var olduğunu varsayın. 111 noktası ve her birinde 11 nokta bulunan 111 doğrusu vardır. $C$, uzunluğu 111 olan ve doğruların gerdiği ikili kod olsun. En küçük uzaklığı 11'dir ve ağırlığı 11 olan kelimeleri doğrulardır (@exr:asm-plane-code). Boyutu 56'dır ve bütün ağırlıklarının 4 ile bölümünden kalan 0 ya da 3'tür. $11 \dots 1$ kelimesi $C$'dedir, dolayısıyla $A_i = A_{111-i}$ [@lam1991].

Bu olgular geriye üç bilinmeyen sayı bırakır. MacWilliams özdeşliği gereğince $A_{12}$, $A_{15}$ ve $A_{16}$ bütün $A_i$'leri belirler. Aramalar, hiçbir düzlemde bu ağırlıklarda kelime olmadığını gösterdi. Demek ki üç sayının hepsi 0'dır ve ağırlıklar, $A_{19} = 24\,675$ ile, @fig:asm-plane10 içindekiler olurdu [@lam1991]. Aramanın son bölümünde C. Lam, L. Thiel ve S. Swiercz, hiçbir düzlemde ağırlığı 19 olan bir kelimenin de olmadığını gösterdi.

::: figure fig:asm-plane10 {fig=d5-asm-plane10 width=1}
Mertebesi 10 olan bir projektif düzlemin kodunda her $i \le 55$ ağırlığından bulunacak kelimelerin sayısı, logaritmik bir ölçekle. Böyle bir düzlem yoktur, dolayısıyla kod da yoktur. Çelişkiyi 19 ağırlığı verdi.
:::

::: proposition prop:asm-lam (Lam, Thiel ve Swiercz) {lean="none: a computer search of many hours by Lam, Thiel and Swiercz; there is no proof in Lean"}
$S(2, 11, 111)$ Steiner sistemi yoktur. Demek ki mertebesi 10 olan bir projektif düzlem yoktur.
:::

İspat uzun bir hesaba dayanır [@lam1989]. Donanımın olası hatalarını Lam'ın kendisi tartışır [@lam1991]. 2021'de ikinci bir program aramanın ana bölümlerinden birini, başka programların kontrol edebileceği sertifikalarla yeniden yaptı [@bright2021]. Demek ki bölünebilme koşulları ve Fisher eşitsizliği gereklidir ama yeterli değildir.

## Genel olarak varlık

Her $t$ için aşikâr olmayan, yani $k$ elemanlı alt kümelerin en az birini içermeyen bir $t$-tasarımı var mıdır? L. Teirlinck 1987'de cevabın evet olduğunu, hepsi farklı bloklarla ispatladı [@teirlinck1987]. P. Keevash 2014'te, sabit $t$, $k$ ve $\lambda$ için bölünebilme koşullarının bütün büyük $v$'ler için yeterli olduğunu ispatladı [@keevash2014]. Bu, her $t$ ile Steiner sistemleri verir. İspat rastgele seçimler kullanır ve küçük bir örnek vermez.

Böyle sorular, bu dizinin tasarımları ve sonlu geometrileri inceleyen D19 cildine aittir.

Lean'de Mathlib'de @thm:asm-lambda-s teoremindeki iki yoldan sayma `Finset.sum_comm` biçiminde, bir matrisin rankı da `Matrix.rank` olarak vardır. Blokları olan nokta kümelerini `IncidenceSystem`, projektif düzlemleri `Configuration.ProjectivePlane` olarak tanımlar. Kasım 2026 sürümünde ne $t$-tasarımlarını ne de Fisher eşitsizliğini bulduk.

Bu bölüm Witt tasarımlarının tekliğini ispatlamadı ve Mathieu gruplarının elemanlarını bulmadı. Yinelenen blokları olan tasarımları ve doğrusal olmayan kodlardan gelen tasarımları ele almadı.

## Geometride düzlemler {#sec:asm-link-g2 link=G2}

Yedi doğru G2'nin [[fano-plane|Fano düzlemini]] oluşturur. Her doğrusu üzerinde $m + 1$ nokta olan bir [[finite-projective-plane|sonlu projektif düzlemin]] [[order-of-projective-plane|mertebesi]] orada $m$'dir. G2 bir düzlemi noktalar ve doğrular için aksiyomlarla tanımlar ve Steiner sistemi olarak tanımımız bunlardan çıkar.

## Deneylerde bloklar {#sec:asm-link-p2 link=P2}

“Blok” sözcüğü deneylerden gelir; orada bir blok, bir tarlanın parselleri gibi, benzer birimlerin bir grubudur. P2'nin [[randomized-block-design|rastgele blok tasarımında]] her blok her işlemi bir kez içerir. Noktaları işlemler olan bir 2-tasarımı, bunun için fazla küçük olan bloklar için bir plandır: herhangi iki işlem aynı $\lambda$ sayıda blokta karşılaşır. Fisher eşitsizliğini böyle planlar için ispatladı.

::: check chk:asm-limits
1. Bir $S(2, 7, 43)$'ün $\lambda_1$ ve $b$ parametreleri ne olurdu? Fisher eşitsizliği onu dışlar mı?
2. Mertebesi 10 olan bir düzlemin iki doğrusunun tek bir ortak noktası vardır. Kelimelerinin toplamının ağırlığı nedir?
3. @prop:asm-lam arama için kullanılan her programın doğru olduğunu mu söyler?
:::
