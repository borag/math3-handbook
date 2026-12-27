---
title: "Ters işlemler: bir adımlı ve iki adımlı denklemler"
source: content/S11-expressions-and-equations/06-undo-it/index.md
source_hash: "a2a08e3a"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir arkadaşınız şöyle diyor: “Bir sayı tutuyorum. İki katını alıyorum ve 3 çıkarıyorum, 11 buluyorum. Tuttuğum sayı kaç?” Tahmin edip deneyebilirsiniz ama daha hızlı bir yol var. Arkadaşınız sayıya iki adım uyguladı. 11'den başlayıp geriye giderek her adımın ters işlemini yaparsanız sayıya ulaşırsınız. @fig:und-opening iki sırayı gösteriyor: ileri doğru adımlar ve bu adımların ters işlemleri.

::: figure fig:und-opening {fig=s11-und-opening width=0.6}
(a) İleri doğru, gizli sayı “2 ile çarpma” ve “3 çıkarma” adımlarından geçer ve 11 olarak çıkar. (b) Geri doğru, 11 ters sırada “3 ekleme” ve “2'ye bölme” adımlarından geçer ve 7 olarak çıkar. (c) Aynı işlem tek satırda. Kontrol: $2 \cdot 7 - 3 = 11$.
:::

Bu bölümde bir denklemdeki adımların ters işlemlerini planlı bir biçimde yapmayı öğreneceksiniz. İki tarafa da uyguladığınız her adım denklemin çözümlerini korur, böylece son satır ilk denklemin çözümünü verir.

::: note {for=teachers}
Bu bölümde $x + a = b$, $ax = b$ ve $ax + b = c$ biçimindeki denklemler ters işlemlerle çözülür. Makineler adımların sırasını, şerit modelleri parçaları, terazi ise bir adımın neden iki tarafa da uygulanması gerektiğini gösterir. Sık görülen üç hataya dikkat edin. Öğrenci ters işlemleri yanlış sırayla yapar; örneğin $3x + 5 = 20$ denkleminde çıkarmadan önce bölme yapar. Öğrenci bir adımı yalnızca bir tarafa uygular. Öğrenci yalnızca bir terimi böler; örneğin $3x + 6 = 12$ denkleminden $x + 6 = 4$ elde eder. Öğrenciden her cevabı ilk denklemde kontrol etmesini isteyin. Wu [@wu2020], bir çözümün her adımının neden denk bir denklem vermesi gerektiğini açıklar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dört işlemin her birinin tersini adlandırmak ve neden hiçbir zaman 0'a bölmediğimizi açıklamak;
- $x + 7 = 12$ ve $4x = 28$ gibi bir adımlı denklemleri çözmek;
- $3x + 5 = 20$ gibi iki adımlı denklemleri, ters işlemleri ters sırayla yaparak çözmek;
- bir çözümün adımlarını, iki tarafa yapılan işlemle birlikte bir sütun hâlinde yazmak;
- bir cevabı ilk denklemde yerine koyarak kontrol etmek.

## Başlamadan önce

Bölüm 5'teki [[equation|denklemleri]], [[unknown|bilinmeyenleri]] ve [[solution|çözümleri]] bilmeniz gerekir. Orada ispatlanan teoremi de bilmeniz gerekir. Bir denklemin iki tarafına da aynı sayıyı ekleyin ya da iki tarafı da 0 olmayan aynı sayıyla çarpın. Böylece aynı [[solution-set|çözüm kümesine]] sahip [[equivalent-equations|denk denklemler]] elde edersiniz. Ayrıca bir [[expression|ifadede]] bir sayıyı [[substitution|yerine koymanız]] ve ifadenin değerini hesaplamanız gerekir.
