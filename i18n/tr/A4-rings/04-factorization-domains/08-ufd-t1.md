---
title: T1'de iki kare toplamları
source: content/A4-rings/04-factorization-domains/08-ufd-t1.md
source_hash: "c66142f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## T1'de iki kare toplamları {#sec:ufd-t1-link link=T1}

Bu kısım bölümü sayı teorisi cildine bağlar ve kitabın geri kalanı ona bağlı değildir. T1, Bölüm 6, iki kare teoremini iki kez ispatlar. İlk ispatı (@thm:sqs-two-squares-prime) Thue lemmasını ve güvercin yuvası ilkesini kullanır ve $\mathbb{Z}$'nin dışına hiç çıkmaz. İkinci ispatı [[gaussian-integer|Gauss tam sayılarını]] sayı olarak ele alır: kalanlı bölme yapar, Öklid algoritmasını çalıştırır ve [[gaussian-prime|Gauss asalları]] için Öklid lemmasını elle ispatlar. Sonra Gauss asallarını listeler (@thm:sqs-gaussian-primes).

T1'de bir Gauss asalı, bölenleri yalnızca tersinir elemanlar ve ilişkili elemanlar olan, sıfırdan farklı ve tersinir olmayan bir sayıdır. Yani @def:ufd-irreducible dilinde bir indirgenemez elemandır. T1, tek türlü çarpanlamaya geçmeden önce bu sayılar için Öklid lemmasını ispatlamak zorundadır. Burada aynı adım genel bir teoremdir: bir PID'de her indirgenemez eleman asaldır (@prop:ufd-pid-irreducible-maximal) ve Öklid algoritmasına yalnızca $\mathbb{Z}[i]$'nin bir PID olduğunu göstermek için ihtiyaç vardır.

Gauss asalları listesinin iki ispatı tek bir noktada ayrılır. T1, $q \equiv 3 \pmod 4$ olan bir $q$ asalının asal kaldığını, $q$'nun iki kare toplamı olmadığını göstererek ispatlar. Bu bölüm bunu ideallerle gösterir: $x^2 + 1$ polinomunun $q$ modülünde kökü olmadığı için $\mathbb{Z}[i]/(q) \cong \mathbb{F}_q[x]/(x^2 + 1)$ bir cisimdir (@prop:ufd-gaussian-mod-p). Bölüm halkasının $q^2$ elemanı vardır; bu halka $\mathbb{F}_{q^2}$ cismidir. $p \equiv 1 \pmod 4$ olan bir $p$ asalı için bölüm halkası, Bölüm 7'deki halkalar için Çin kalan teoremi gereğince $\mathbb{F}_p \times \mathbb{F}_p$ olur. $p = 2$ için bölüm halkasında, @ex:rquo-f2-not-field içindeki gibi, bir nilpotent eleman vardır. Bu üç bölüm halkası türü, @fig:ufd-split-inert içindeki üç asal türüdür. Aynı örüntü cebirsel tam sayıların her halkasında geçerlidir ve T2 bunu geliştirir.
