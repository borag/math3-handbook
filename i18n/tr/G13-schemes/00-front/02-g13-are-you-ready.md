---
title: "Hazır mısınız?"
source: content/G13-schemes/00-front/02-g13-are-you-ready.md
source_hash: "07462b4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın A7 Değişmeli Cebir, F6 Kategori Teorisi ve G7 Cebirsel Varyeteler kitaplarından ve onların kapanışındaki A6'dan kullandığı becerileri kontrol eder. 15 soru var. Kurşun kalemle çözün, bilgisayar kullanmayın. Çoğu kişi için yaklaşık 45 dakika gerekir. Cevaplar kitabın sonunda, @sec:g13-answers kısmındadır ve her cevap, o beceriyi öğreten kısmı adlandırır.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabının adlandırdığı kısmı okuyun. Soru 1, 12 ve 13 Bölüm 1'den itibaren, soru 2, 3 ve 9 Bölüm 2'den itibaren, soru 10 ve 11 Bölüm 4'ten itibaren gerekir. Soru 6 Bölüm 5 için, soru 5 ve 14 Bölüm 6 ve 7 için gerekir. Soru 4 ve 7 Bölüm 8 için, soru 8 Bölüm 9 için, soru 15 Bölüm 10 için, soru 7 yeniden Bölüm 11 için gerekir.

Bütün sorularda $k$ bir cisimdir ve bütün halkalar değişmelidir.

## Değişmeli halkalar

1. $\mathbb{Z}/12$'nin bütün asal ideallerini ve bütün nilpotent elemanlarını bulun. Sonra aynısını $k[x]/(x^2)$ için yapın.
2. $p = 2$, $p = 3$ ve $p = 5$ için $\mathbb{Z}[i]/(p)$ halkasını betimleyin. Her durumda kaç asal ideali vardır?
3. $\mathbb{Z}$'nin 6 elemanındaki $\mathbb{Z}[1/6]$ yerelleştirmesini ve asal ideallerini betimleyin. Sonra, $f$ ve $g$ bir $A$ halkasının birim idealini üretsin ve $m$, bir $M$ $A$-modülünün bir elemanı olsun. $m$'nin $M_f$'de ve $M_g$'de $0$'a gittiğini varsayın. $m = 0$ olduğunu gösterin.
4. $A$, maksimal ideali $\mathfrak{m}$ olan bir yerel halka, $M$ ise sonlu üreteçli bir $A$-modülü olsun. $m_1, \dots, m_r$'nin sınıfları $M/\mathfrak{m}M$'yi üretiyor. $m_1, \dots, m_r$'nin $M$'yi ürettiğini gösterin. $\mathbb{Z}_{(p)}$ üzerindeki $\mathbb{Q}$ modülü bununla neden çelişmez?
5. $R$, paydası tek sayı olan kesirlerin halkası olsun. $\mathbb{Q}$'daki her $x \neq 0$ için $x$ ile $1/x$'ten en az birinin $R$'de olduğunu gösterin. $2^n(3/4, 5/6, 1)$'in üç bileşeni $R$'de ve bunların en az biri $R$'nin bir tersinir elemanı olacak biçimde bir $n$ tam sayısı bulun.
6. $\mathbb{Z}[\sqrt{5}]$'in kesirler cismindeki tam kapanışını bulun.
7. 2 ile çarpma, $\mathbb{Z} \to \mathbb{Z}$ birebir bir dönüşümdür. $\mathbb{Z}/2$ ile tensör çarpımını aldıktan sonra da birebir midir? Peki $\mathbb{Q}$ ile? $\mathbb{Q}$, $\mathbb{Z}/2$ ve $\mathbb{Z}[x]/(2x)$ $\mathbb{Z}$-modüllerinden hangileri düzdür?
8. $I$, $\mathbb{Z}[\sqrt{-5}]$'in $(2, 1 + \sqrt{-5})$ ideali olsun. $I^2 = (2)$ olduğunu ve $I$'nın bir esas ideal olmadığını gösterin.

## Tensör çarpımları, kategoriler ve demetler

9. $\mathbb{Z}/4 \otimes_{\mathbb{Z}} \mathbb{Z}/6$, $k[x] \otimes_k k[y]$ ve $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$'yi hesaplayın.
10. Kümelerin $X \to Z$ ve $Y \to Z$ dönüşümlerinin geri çekmesi nedir? Değişmeli halkalar kategorisinin karşıt kategorisinde geri çekme nedir?
11. $F$, bir $A$ halkasını, $A^2$'deki $ab = 1$ olan $(a, b)$ ikililerinin kümesine gönderen funktör olsun. $F$'yi hangi halka temsil eder? $F$'den, bir halkayı elemanlarının kümesine gönderen funktöre giden doğal dönüşümler nelerdir?
12. $\mathbb{R}$'nin bir $U$ açık kümesi için $P(U)$, sınırlı ve sürekli $U \to \mathbb{R}$ fonksiyonlarının kümesi olsun. $P$ ön demeti bir demet midir? Demetleştirmesi nedir? İkisinin sapları birbirine göre nasıldır?
13. $f$, bir $X$ uzayından bir noktaya giden dönüşüm olsun. $X$ üzerindeki bir $\mathcal{F}$ demeti için $f_\ast\mathcal{F}$'yi ve nokta üzerinde bir demet olarak görülen bir $G$ kümesi için $f^{-1}G$'yi betimleyin.

## Varyeteler

14. $k$ cebirsel kapalı ve $C$, $\mathbb{A}^2$'deki $xy = 1$ eğrisi olsun. $(x, y) \mapsto y$ izdüşümünün $C$'yi $\mathbb{A}^1$'de kapalı olmayan bir kümenin üzerine gönderdiğini gösterin. Şimdi $\mathbb{A}^2$'yi, $x$, $\mathbb{P}^1$ üzerinde bir koordinat olmak üzere, $\mathbb{P}^1 \times \mathbb{A}^1$'in içine koyun. $C$'nin kapanışı hangi noktayı ekler ve kapanışın görüntüsü nedir?
15. $k$ cebirsel kapalı olsun. $y^2 = x^3 - x$ düzlem eğrisinin tekil noktalarını bulun. Karakteristik 2 durumunu ayrıca ele alın.
