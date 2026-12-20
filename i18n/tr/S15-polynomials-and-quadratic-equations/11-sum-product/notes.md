---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/notes.md
source_hash: "4da4296f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Toplamı ya da farkı ve çarpımı verilen iki sayıyı bulma problemleri, cebirin en eski problemleri arasındadır. Eski Babil döneminin, yaklaşık MÖ 1900 ile 1600 arasının tabletleri [@oconnor2000py] bunlardan çoğunu içerir. Bu problemler çoğunlukla bir dikdörtgenin uzunluğu ve genişliği olarak verilir. Bir tablet, alanı 60 olan ve uzunluğu genişliğinden 7 fazla olan bir dikdörtgeni sorar. Yazıcı 7'yi ikiye böler, yarısının karesini alır, alanı ekler, karekökünü alır ve yarıyı önce ekleyip sonra çıkarır [@oconnor2000z]. Bunlar @ex:vieta-difference ve @exr:vieta-babylon ile yapılan adımlardır. Yazıcılar sayıları 60 tabanında yazdı ve ispat vermedi, ama yöntem doğrudur.

François Viète (1540-1603) bir Fransız hukukçu ve kraliyet danışmanıydı. Matematikçi olarak bir görevi olmadan matematikle uğraştı. Bilinen sayılar için de bilinmeyenler için de harf kullandı: bilinmeyenler için ünlü harfleri, bilinenler için ünsüz harfleri. Böylece bir türün bütün denklemleri için tek seferde bir kural yazabildi. Bir denklemin pozitif kökleri ile katsayıları arasındaki bağlantıyı biliyordu [@oconnor2000a]. Formüllerimiz onun adını, Latince biçimi olan Vieta olarak taşır.

Albert Girard genel kuralı 1629'da, Invention nouvelle en l'algèbre adlı kısa bir kitapta verdi. Herhangi bir dereceden bir denklemin her katsayısının köklerin çarpımlarının bir toplamı olduğunu, @exr:vieta-cubic ile yapılana benzer biçimde gösterdi. Negatif kökleri de kabul etti ve sanal köklerden söz etti [@oconnor2010].

## Buradan nereye

@exr:vieta-cubic, 3. dereceden bir denklem için formülleri gösterir. $n$. derece için katsayılar, işaret farkıyla, köklerin birer, ikişer, $n$'ye kadar birlikte alınan çarpımlarının toplamlarıdır. S23, karmaşık sayıları ekler. Karmaşık sayılarla her ikinci dereceden denklemin, $D < 0$ olduğunda da, iki kökü vardır ve Vieta formülleri $D \ge 0$ koşulu olmadan geçerlidir. Yüksek cebir, köklerin her simetrik polinomunun katsayıların bir polinomu olduğunu ispatlar.

Bölüm 12, $x + y = 5$, $xy = 6$ gibi sistemleri çözmek için @prop:vieta-converse önermesini kullanır (@sec:sys-symmetric) ve teğet doğruları bulmak için çift katlı kökten yararlanır (@sec:sys-tangent).

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], köklerin toplamını ve çarpımını ve $r^2 + s^2$ gibi ifadeleri birçok problemle ele alır. Rusczyk [@rusczyk2007], Vieta formüllerini sık kullanır, 3. dereceden denklemler için de, @exr:vieta-cubic içindeki gibi. Jacobs [@jacobs1979], kökleri çarpanlara ayrılmış biçimle ilişkilendirir. 9. sınıf için yazılmış Japon kitabı [@kodaira1992b], ikinci dereceden denklemleri çarpanlara ayırarak ve formülle çözer.
