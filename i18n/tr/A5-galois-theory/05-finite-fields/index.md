---
title: Sonlu cisimler
source: content/A5-galois-theory/05-finite-fields/index.md
source_hash: "f30d3095"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu cisim, Galois teorisinin tamamının bir arada gerçekleştiği en küçük yerdir. Her sonlu cismin bir $p$ asalı için $p^n$ elemanı vardır. Bu tür her sayı için izomorfizma farkıyla tek bir cisim vardır ve bu cisim $\mathbb{F}_{p^n}$ ile yazılır. Alt cisimleri kolayca listelenir, otomorfizmaları devirli bir grup oluşturur ve her sonlu genişlemesi basittir. Bu bölüm bu olguları elle ispatlar. Bölüm 6 ise bunları temel teoremin ilk tam örneği olarak okur.

Tam tablolu ilk örnek $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ cismidir. Sıfırdan farklı yedi elemanı, $x$'in $\alpha$ sınıfının $1, \alpha, \alpha^2, \dots, \alpha^6$ kuvvetleridir. Bu yüzden $\mathbb{F}_8$ içindeki çarpma, üslerin 7 modülünde toplanmasıdır ve çarpım tablosu kaydırılmış bir örüntüdür (@fig:ffld-opening).

::: figure fig:ffld-opening {fig=a5-ffld-opening width=0.95}
$\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ cisminin çarpım tablosu. Satırlar ve sütunlar $0, 1, \alpha, \dots, \alpha^6$ elemanlarıdır ve her hücre çarpımı $\alpha$'nın bir kuvveti olarak gösterir. $\alpha^i\alpha^j = \alpha^{i + j \bmod 7}$ olduğundan eşit hücreler ters köşegenler üzerinde yer alır ve renkler bu köşegenler boyunca uzanır.
:::

Olgular tek bir polinomdan gelir. $q$ elemanlı bir cisimde her eleman $a^q = a$ eşitliğini sağlar, bu yüzden cisim $x^q - x$ polinomunun köklerinin kümesidir. Bu tek gözlem; varlığı, tekliği, alt cisimleri ve $x^q - x$ polinomunun indirgenemez polinomların çarpımı olarak yazılışını verir. A4'teki $a \mapsto a^p$ Frobenius dönüşümünün de bütün otomorfizma grubunu ürettiği ortaya çıkar.

Son kısım hesaplamaya döner. Doğrusal geri beslemeli kaydırma yazmacı, $\mathbb{F}_2[x]/(f)$ içinde $x$ ile çarpmadır ve periyodu $x$'in mertebesidir. $\mathbb{F}_{256}$ cismi, AES şifresinin içindeki aritmetiktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- indirgenemez polinomlardan $\mathbb{F}_4$, $\mathbb{F}_8$, $\mathbb{F}_9$ ve $\mathbb{F}_{16}$ cisimlerini kurmak ve bunların içinde hesap yapmak;
- $p^n$ elemanlı bir cismin var olduğunu ve izomorfizma farkıyla tek olduğunu ispatlamak;
- $\mathbb{F}_q^\times$ grubunun bir üretecini bulmak ve bununla ayrık logaritmaları hesaplamak;
- $\mathbb{F}_{p^n}$ cisminin alt cisimlerini listelemek ve kafeslerini çizmek;
- $\mathbb{F}_{p^n}$ cisminin otomorfizmalarını ve bir elemanın eşleniklerini betimlemek;
- $x^{p^n} - x$ polinomunu indirgenemez polinomların çarpımı olarak yazmak ve bir polinomun indirgenemezliğini Rabin testiyle test etmek;
- doğrusal geri beslemeli bir kaydırma yazmacının periyodunu bulmak ve AES cisminde hesap yapmak.

## Ön koşullar

Bölüm 1'den [[element-minimal-polynomial|bir elemanın minimal polinomu]] ile kule yasasını ve sonucunu (@cor:fext-degree-divides) bilmeniz gerekir. Bölüm 2'den [[splitting-field|parçalanma cisimlerini]] ve onların tekliğini (@thm:splf-uniqueness) ve otomorfizmalar üzerindeki sınırı (@thm:splf-aut-bound) bilmeniz gerekir. Bölüm 4'ten [[formal-derivative|formal türevi]] ve sonlu cisimlerin mükemmel olduğu olgusunu (@thm:sepn-perfect-fields) bilmeniz gerekir. A4'ten [[frobenius-map|Frobenius dönüşümünü]] (@prop:idom-frobenius-hom), [[quotient-ring|bölüm halkası]] $F[x]/(f)$ yapısını ve indirgenemez polinomların sayısını (@thm:irrt-count) bilmeniz gerekir. A3'ten [[order-of-element|elemanın mertebesini]], Lagrange teoremini ve $F^\times$ grubunun sonlu bir alt grubunun [[cyclic-group|devirli grup]] olduğu olgusunu (@prop:fab-field-cyclic) bilmeniz gerekir.
