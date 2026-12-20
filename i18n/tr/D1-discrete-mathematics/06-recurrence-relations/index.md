---
title: İndirgeme bağıntıları
source: content/D1-discrete-mathematics/06-recurrence-relations/index.md
source_hash: "6d748528"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Farklı büyüklükte üç disk bir çubuğun üzerinde duruyor, en büyüğü en altta. Onları her seferinde bir disk taşıyarak ikinci bir çubuğa götürmeniz gerekiyor ve hiçbir diski kendisinden küçük bir diskin üzerine koyamazsınız. Üçüncü bir çubuk yardım için boştur. Kaç hamle gerekir? Peki 64 diskle kaç hamle gerekir? Taşımanın bütün yollarını denemeniz gerekmez. $n$ diskle önce üstteki $n - 1$ diski en büyük diskin üstünden başka yere almanız, sonra en büyük diski taşımanız, sonra $n - 1$ diski onun üzerine geri getirmeniz gerekir. Böylece $n$ disk için sayı, $n - 1$ disk için olan sayıdan gelir.

::: figure fig:rec-hanoi {fig=d1-hanoi width=0.9}
Üç diskli Hanoi kuleleri. İlk üç hamle üstteki iki diski 2. çubuğa taşır, 4. hamle en büyük diski 3. çubuğa taşır, son üç hamle de iki diski onun üzerine taşır.
:::

Bir dizinin her terimini kendisinden önceki terimlerden veren kurala indirgeme bağıntısı denir. İndirgeme bağıntılarıyla F1 Bölüm 7'de, ana örneği [[fibonacci-number|Fibonacci sayıları]] olan [[recursive-definition|özyinelemeli tanımlar]] olarak karşılaştınız. Orada tümevarım, bir tahmininiz olduktan sonra bir dizi hakkındaki olguları ispatlıyordu. Bu bölüm, sabit katsayılı doğrusal indirgeme bağıntılarının geniş sınıfı için formülleri tahmin olmadan bulur. Yöntem, diziler hakkındaki bir soruyu bir polinomun kökleri hakkındaki bir soruya çevirir. Yöntem, Fibonacci sayılarının neden $(1 + \sqrt{5})/2$ altın oranının kuvvetleri gibi büyüdüğünü açıklar ve onları hesaplamak için hızlı bir yol verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $n$ büyüklüğünde nesneleri daha küçük nesnelere ayırarak bir sayma problemi için bir indirgeme bağıntısı kurmak;
- sabit katsayılı doğrusal bir indirgeme bağıntısını, karakteristik polinomunun kökleri farklıyken de bazı kökleri katlıyken de bu köklerden çözmek;
- fazladan bir terimi olan doğrusal bir indirgeme bağıntısını, bir özel çözüm artı o terim olmadan bağıntının çözümleri olarak çözmek;
- Fibonacci sayıları için Binet formülünü ispatlamak ve onu bu sayıların büyüklüğünü ve $F_{n+1}/F_n$ oranlarını kestirmek için kullanmak;
- büyük $n$ için $F_n$'yi hızlı ikiye katlamayla yaklaşık $\log_2 n$ adımda hesaplamak ve kayan noktalı aritmetiğin nerede bozulduğunu söylemek;
- doğrusal olmayan bazı indirgeme bağıntılarını bir dönüşümle doğrusal olanlara çevirmek.

## Ön koşullar

F1 Bölüm 7'deki [[recursive-definition|özyinelemeli tanımlara]], [[strong-induction|güçlü tümevarıma]] ve [[fibonacci-number|Fibonacci sayılarına]] ve oradaki Fibonacci özdeşlikleri alıştırmalarına ihtiyacınız var. Bölüm 1 ve 2'deki sayma yöntemlerine ihtiyacınız var: [[sum-rule|toplama ilkesi]], [[word|kelimeler]] ve [[binomial-coefficient|binom katsayıları]]. Okul cebirinden polinomlara, köklerine ve ikinci dereceden denklemin kök formülüne ihtiyacınız var. Kısım 2 karmaşık köklerle bir örnekte bir kez karşılaşır; bölümün geri kalanı gerçek sayıları kullanır.
