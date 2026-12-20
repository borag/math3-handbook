---
title: Sabit katsayılı doğrusal sistemler ve matris üsteli
source: content/N4-ordinary-differential-equations/02-linear-systems/index.md
source_hash: "1df2c1c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birbirine eşit iki kütle eşit yaylara asılı ve zayıf bir yay onları birbirine bağlıyor. Birinci kütleyi aşağı çekin ve bırakın. Birinci kütle salınır, salınımı yavaş yavaş söner ve ikinci kütle salınmaya başlar. Bir süre sonra birinci kütle neredeyse durur, ikincisi ise tam genlikle salınır. Sonra hareket geri geçer. @fig:lsys-opening iki konumu zamana karşı gösteriyor. Sistem doğrusaldır: her ivme, konumların sabit bir birleşimidir. Bir değişken değişikliği onu birbiriyle etkileşmeyen iki yaya çevirir: konumların toplamı ve farkı, birbirinden azıcık farklı frekanslarla salınır. Hareketin yavaş aktarımı, iki frekansın farkıdır.

::: figure fig:lsys-opening {fig=n4-lsys-opening width=0.9}
Zayıf bir yayla bağlanmış iki kütle; $x_1'' = -x_1 + 0.1(x_2 - x_1)$ ve $x_2'' = -x_2 - 0.1(x_2 - x_1)$. $t = 0$ anında birinci kütle $1$'de, ikinci kütle $0$'dadır ve ikisi de durgundur. (a) Birinci kütlenin $x_1$ konumu. (b) İkinci kütlenin $x_2$ konumu. Kesikli eğriler, $\delta = (\sqrt{1.2} - 1)/2$ olmak üzere $\pm\cos(\delta t)$ ve $\pm\sin(\delta t)$ zarflarıdır.
:::

Bu bölüm, $A$ sabit bir matris olmak üzere $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ biçimindeki bütün doğrusal sistemleri çözer. A1 ve A2 araçları verdi: $e^{tA}$ üsteli, özdeğerler ve Jordan biçimi. Burada bunlar bir diferansiyel denklem teorisine dönüşür. Üstel, zorlama terimi olmayan sistemi çözer ve $e^{(t - s)A}$ ile alınan bir integral zorlamayı ekler. Düzlemde $A$'nın izi ve determinantı, bütün çözümlerin resmini belirler. Sabit katsayılı $n$. mertebeden bir denklem kılık değiştirmiş bir sistemdir. Bu yüzden çözümleri $t^k e^{\lambda t}$ terimlerinin toplamıdır ve doğal bir frekansa yakın periyodik bir kuvvet rezonans verir. Laplace dönüşümü aynı problemleri cebire çevirir.

Doğrusal sistemler, doğrusal olmayanlar için de ilk adımdır. Bir denge noktasının yakınında doğrusal olmayan bir sistem kendi doğrusal kısmına benzer. Bu bölümün resimlerinin onu ne zaman tanımladığını Bölüm 9 gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $n$. mertebeden bir denklemi birinci mertebeden bir sistem olarak yazmak ve yay, devre ve bağlı kütle sistemlerini kurmak;
- $e^{tA}\mathbf{x}_0$'ın, $\mathbf{x}(0) = \mathbf{x}_0$ koşuluyla $\mathbf{x}' = A\mathbf{x}$ sisteminin tek çözümü olduğunu ispatlamak;
- $e^{tA}$'yı özvektörlerden, Jordan biçiminden ve Putzer yöntemiyle hesaplamak;
- düzlemsel bir sistemin faz portresini çizmek ve türünü iz ile determinanttan okumak;
- zorlamalı bir sistemi sabitlerin değişimi ile çözmek ve sistemin bir basamak kuvvete ve periyodik bir kuvvete tepkisini bulmak;
- $n$. mertebeden bir doğrusal denklemin genel çözümünü yazmak, belirsiz katsayılar ile bir özel çözüm bulmak ve bir yayın rezonans eğrisini hesaplamak;
- bir başlangıç değer problemini Laplace dönüşümü ile çözmek.

## Ön koşullar

A1, Bölüm 9'dan matris üstelini ve ilk özelliklerini (@def:matrix-exponential, @thm:exp-diagonal, @thm:linear-ode) ve iz ile determinanta dayanan kararlılık testini (@cor:dyn-trace-det) bilmeniz gerekir. A2'den Cayley-Hamilton teoremini (@thm:minp-cayley-hamilton), bir Jordan bloğunun üstelini (@thm:jor-exp-block) ve gerçek Jordan biçimini (@thm:jor-real) bilmeniz gerekir. N1'den mutlak yakınsak serilerin Cauchy çarpımını (@thm:cauchy-product) ve has olmayan integralleri, N2'den Fubini teoremini (@thm:fubini-region) bilmeniz gerekir. N3'ten, operatör normu ile donatılmış matrisler uzayının tam olduğunu bilmeniz gerekir. Bölüm 1, birinci mertebeden doğrusal denklemlerin çözümlerini verdi. Bunlar $n = 1$ durumudur.
