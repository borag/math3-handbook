---
title: "Ergodiklik, zayıf karıştırma ve karıştırma"
source: content/N16-ergodic-theory/04-mixing/index.md
source_hash: "e2c59f03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fincan kahveye süt dökün ve karıştırın. Kısa süre sonra her kaşıkta aynı oranda süt vardır. Yalnızca fincanı çevirirseniz süt döner durur ve sonsuza dek tek bir beyaz leke olarak kalır. @fig:wmx-opening, simidin bu iki şeyi yapan iki dönüşümünü gösterir. İkisi de alanı korur ve ikisi de ergodiktir. Fark nedir?

::: figure fig:wmx-opening {fig=n16-wmx-opening width=0.95}
$0$, $2$, $4$ ve $8$ adımdan sonra bir disk. Üstte: kedi dönüşümü; son karede diskin $4000$ noktası vardır. Altta: simidin bir ötelemesi.
:::

Bu bölüm, $n$ anında $B$'de olan noktaların $T^{-n}B$ kümesini başlangıç noktalarının bir $A$ kümesiyle karşılaştırır. Ergodiklik, iki kümenin $n$ üzerinden ortalamada bağımsız olduğunu söyler. Karıştırma, $n$ büyüdükçe bağımsız hâle geldiklerini söyler. İkisinin arasında zayıf karıştırma vardır; onda bağımsızlık hemen hemen bütün anlarda geçerlidir. Çarpımlara ve aynı anda birkaç zamana geçen özellik budur ve Szemerédi teoreminin Bölüm 11'deki ispatının ona ihtiyacı vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Markov kaydırmasının ya da bir simit dönüşümünün ergodik ya da karıştırıcı olup olmadığına bir matristen karar vermek;
- zayıf karıştırmanın beş biçimini kullanmak ve onu engelleyen özfonksiyonları bulmak;
- bir dönüşümün birkaç kuvveti boyunca ortalamaların limitini bulmak;
- Chacon dönüşümünü kesme ve istiflemeyle kurmak ve onun zayıf karıştırıcı olduğunu, karıştırıcı olmadığını ispatlamak;
- korelasyonları kesin olarak ve örneklemlerle hesaplamak.

## Ön koşullar

Bölüm 1'den sistemlere ve örneklerine (@def:mps-system, @thm:mps-toral, @def:mps-markov), $U_T$ operatörüne (@def:mps-koopman) ve ergodikliğin biçimlerine (@thm:mps-ergodic-forms) ihtiyacınız var. Bölüm 2'den Rokhlin kulelerine (@thm:prc-rokhlin), Bölüm 3'ten ortalama ergodik teoreme (@thm:bkh-von-neumann) ihtiyacınız var. N6 sonlu ölçüler için teklik teoremini (@thm:salg-uniqueness) ve Fubini teoremini (@thm:fub-fubini), N7 kompakt operatörleri ve onlar için spektral teoremi (@prop:fred-ideal, @thm:cst-spectral) verir. A1 ve A2'de Perron teoremi ile indirgenemez ve ilkel matrisler vardır (@thm:perron-positive, @def:man-irreducible, @def:man-primitive). P1'de bir Markov zincirinin durağan dağılımı (@thm:stationary-exists-unique), P3'te sonlu bir kısımla yaklaşım (@lem:indep-approximation) vardır.

Bu bölümde $(X, \mathcal{B}, \mu, T)$ bir sistemdir, dolayısıyla $\mu(X) = 1$'dir. Aksini söylemedikçe buradaki hiçbir teorem tersinir bir dönüşüm ya da standart bir uzay gerektirmez. Yalnızca bir dönüşüm olduğunda $U_T$ yerine $U$ yazarız. $L^2 = L^2(\mu)$'deki bütün fonksiyonlar karmaşıktır ve $\langle f, g \rangle = \int f \overline{g} \, d\mu$'dür.
