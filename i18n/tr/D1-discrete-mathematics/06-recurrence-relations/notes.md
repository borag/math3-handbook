---
title: Notlar
source: content/D1-discrete-mathematics/06-recurrence-relations/notes.md
source_hash: "942f2891"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pisalı Leonardo, tavşanlar problemini 1202 tarihli aritmetik kitabı Liber Abaci'ye koydu [@sigler2002]. “Fibonacci sayıları” adı çok sonra, bu sayıları ve @exr:rec-binet-identities alıştırmasındaki $L_n$ sayılarını 1878 tarihli uzun bir makalede inceleyen E. Lucas'tan geldi [@lucas1878]. Bu makale @exr:rec-fibonacci-gcd alıştırmasındaki bölünebilirlik olgularını da içerir. Hanoi kulelerini de Lucas icat etti. Bulmacayı 1883'te takma bir adla, rahiplerin 64 altın diski taşıdığı bir tapınak hikâyesiyle birlikte oyuncak olarak sattı. Hikâye, onun matematik oyunları kitabında basılıdır [@lucas1893].

Kısım 2 ile 4 arasındaki yöntem, on sekizinci yüzyılda A. de Moivre, D. Bernoulli, L. Euler ve J. L. Lagrange'ın yinelemeli seriler ve fark denklemleri üzerine çalışmalarında gelişti. De Moivre @thm:binet teoremindeki formülü 1730'da biliyordu. J. Binet formülü 1843'te doğrusal fark denklemleri üzerine bir makalede yayımladı [@binet1843] ve formül onun adıyla anılır oldu. J. Steiner, doğruların ve düzlemlerin düzlemi ve uzayı ayırdığı bölgeleri, @prop:lines-regions önermesinde ve @exr:rec-regions-space alıştırmasında olduğu gibi, 1826'da saydı [@steiner1826]. D. D. Wall, Fibonacci sayılarının $m$ modülündeki periyotlarını 1960'ta inceledi [@wall1960]. Onlarla ilgili birkaç soru hâlâ açıktır.

Hızlı ikiye katlamanın arkasındaki $F_{2k} = F_k(2F_{k+1} - F_k)$ ve $F_{2k+1} = F_k^2 + F_{k+1}^2$ eşitlikleri, satırları $(1, 1)$ ve $(1, 0)$ olan matrisin kuvvetlerinden de çıkar; iki fikir de algoritmaların analizinde görülür. G. Lamé, Öklid algoritmasının adım sayısını sınırlamak için 1844'te Fibonacci sayılarını kullandı [@knuth1997, Kısım 4.5.3].

## Buradan nereye

Bölüm 7 doğrusal indirgeme bağıntılarını üreteç fonksiyonlar ve basit kesirlerle yeniden çözer, Kısım 6'daki doğrusal olmayan Catalan kuralını da çözer. Bölüm 16, $T(n) = aT(n/b) + f(n)$ böl ve yönet kuralını bütün $n$'ler için ele alır. Kısım 2 ve 3'teki teoremleri A1 Doğrusal Cebir açıklar: orada $k$. mertebeden homojen bir kuralın çözümleri $k$ boyutlu bir vektör uzayı oluşturur. $(a_n, \dots, a_{n+k-1})$ penceresinden bir sonrakine geçiş bir matristir ve bu matrisin özdeğerleri karakteristik polinomun kökleridir. N1 Bölüm 17'deki doğrusal diferansiyel denklemler de aynı örüntüyü izler; orada $r^n$ yerine $e^{rx}$, iki katlı bir kök için de $x e^{rx}$ vardır. Sayılar kuramında Fibonacci ve Lucas sayıları asallık testleri verir ve @exr:rec-pisano alıştırmasındaki periyotlar açık problemlere götürür.

## Başka kitaplar

[@graham1994, Bölüm 1] Hanoi kuleleri ve düzlemdeki doğrularla başlar ve bunları Kısım 1'deki gibi tahmin ve tümevarımla çözer. [@graham1994, Kısım 6.6] Fibonacci sayıları için birçok özdeşlik içerir. [@levin2019, Kısım 2.4] indirgeme bağıntılarını bu bölümün düzeyinde karakteristik polinomla çözer ve çok sayıda alıştırma sunar. [@lovasz2003, Bölüm 4] Fibonacci sayıları ve Binet formülü üzerine kısa ve okunaklı bir bölümdür. [@stanley2012, Bölüm 4] doğrusal indirgeme bağıntılarını rasyonel üreteç fonksiyonlar yoluyla, daha yüksek bir düzeyde ele alır.
