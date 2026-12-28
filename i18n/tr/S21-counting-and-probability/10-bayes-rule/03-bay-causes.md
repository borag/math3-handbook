---
title: "Birkaç neden"
source: content/S21-counting-and-probability/10-bayes-rule/03-bay-causes.md
source_hash: "97b32513"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tıbbi testte pozitif bir sonucun iki nedeni vardı: hastalık ya da testin sağlıklı bir kişide yaptığı hata. Çoğu zaman ikiden fazla neden vardır. Arızalı bir telefon üç fabrikadan birinden gelmiş olabilir ve bir araba üç kapıdan birinin arkasında olabilir. Bayes kuralı, her parçalanış için aynı biçimde işler.

## Bir parçalanış için kural

::: theorem thm:bay-general (Bir parçalanış için Bayes kuralı)
$A_1, A_2, \dots, A_k$, örnek uzayın bir parçalanışı olsun ve her $i$ için $P(A_i) > 0$ olsun. $B$ de $P(B) > 0$ olan bir olay olsun. O zaman her $j$ için şu eşitlik geçerlidir:
$$ P(A_j \mid B) = \frac{P(B \mid A_j) \cdot P(A_j)}{P(B \mid A_1) \cdot P(A_1) + P(B \mid A_2) \cdot P(A_2) + \dots + P(B \mid A_k) \cdot P(A_k)}. $$
:::

::: proof
@thm:cnd-swap gereğince $P(A_j \mid B) \cdot P(B) = P(B \mid A_j) \cdot P(A_j)$ olur. Toplam olasılık kuralına (@thm:cnd-total) göre $P(B)$, paydadaki toplamdır. $P(B)$'ye bölün.
:::

@thm:bay-rule teoremindeki kural, $A$ ve $A^{c}$ parçalanışıyla $k = 2$ durumudur. Bir ağaçta her $A_i$, ilk aşamanın bir dalıdır. Pay, $A_j$ üzerinden $B$'ye giden yoldur. Payda ise $B$'de biten bütün yolların toplamıdır. $j = 1, \dots, k$ için bulunan cevapların paydası aynıdır, bu yüzden toplamları 1 eder.

::: example ex:bay-phones (Üç fabrika)
Bir dükkân üç fabrikadan telefon satıyor. 1 numaralı fabrika telefonların $\%50$'sini, 2 numaralı fabrika $\%30$'unu, 3 numaralı fabrika $\%20$'sini üretiyor. Arızalı telefon oranı 1 numaralı fabrika için $\%1$, 2 numaralı fabrika için $\%2$, 3 numaralı fabrika için $\%5$'tir. Bir müşteri arızalı bir telefonu geri getiriyor. En olası kaynak hangi fabrikadır?

“Arızalı” sonucuna giden yolların olasılıkları şunlardır:
$$ 0.5 \cdot 0.01 = 0.005, \qquad 0.3 \cdot 0.02 = 0.006, \qquad 0.2 \cdot 0.05 = 0.010, $$
Bunların toplamı $P(\text{arızalı}) = 0.021$ olur. Buna göre şu olasılıklar bulunur:
$$ P(\text{fabrika } 1 \mid \text{arızalı}) = \frac{5}{21}, \qquad P(\text{fabrika } 2 \mid \text{arızalı}) = \frac{6}{21} = \frac{2}{7}, \qquad P(\text{fabrika } 3 \mid \text{arızalı}) = \frac{10}{21}. $$
3 numaralı fabrika en az telefonu üretir ama arızalı bir telefonun en olası kaynağıdır.
:::

## Üç kapı

Bir yarışma programında üç kapalı kapı var. Bir kapının arkasında araba, diğer ikisinin her birinin arkasında birer keçi var. Siz 1 numaralı kapıyı seçiyorsunuz. Sunucu arabanın nerede olduğunu biliyor. Diğer iki kapıdan, her zaman arkasında keçi olan birini açıyor ve ikisinin de arkasında keçi varsa rastgele birini seçiyor. Diyelim ki 3 numaralı kapıyı açtı. Sonra size 2 numaralı kapıya geçmeyi öneriyor. Geçmeli misiniz?

Pek çok kişi, kapalı kalan iki kapının artık eş olasılıklı olduğunu söyler. Bayes kuralı başka bir şey söyler.

::: example ex:bay-doors (Kapıyı değiştirin)
$C_i$, “araba $i$ numaralı kapının arkasında” olayı olsun ve her $i$ için $P(C_i) = \frac{1}{3}$ olsun. $H$, “sunucu 3 numaralı kapıyı açar” olayı olsun. Sunucunun kuralı, @fig:bay-doors içindeki resimde görülen ağacı verir:

- araba 1 numaralı kapının arkasındaysa 2 ya da 3 numaralı kapıyı rastgele seçer, yani $P(H \mid C_1) = \frac{1}{2}$;
- araba 2 numaralı kapının arkasındaysa 3 numaralı kapıyı açmak zorundadır, yani $P(H \mid C_2) = 1$;
- araba 3 numaralı kapının arkasındaysa onu açamaz, yani $P(H \mid C_3) = 0$.

@thm:bay-general teoremindeki payda $\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + 0 \cdot \frac{1}{3} = \frac{1}{2}$ olur. Buna göre
$$ P(C_1 \mid H) = \frac{\frac{1}{6}}{\frac{1}{2}} = \frac{1}{3}, \qquad P(C_2 \mid H) = \frac{\frac{1}{3}}{\frac{1}{2}} = \frac{2}{3}. $$
2 numaralı kapıya geçerseniz arabayı $\frac{2}{3}$ olasılıkla kazanırsınız. 1 numaralı kapıda kalırsanız $\frac{1}{3}$ olasılıkla kazanırsınız.
:::

::: figure fig:bay-doors {fig=s21-bay-doors width=0.8}
1 numaralı kapıyı seçtikten sonra üç kapının ağacı. İlk aşama, arabayı 1, 2 ya da 3 numaralı kapının arkasına koyar ve her birinin olasılığı üçte birdir. İkinci aşama, sunucunun açtığı kapıdır. “Sunucu 3 numaralı kapıyı açar” sonucunda biten iki yolun olasılıkları altıda bir ve üçte birdir. Yani araba 2 numaralı kapının arkasında, 1 numaralı kapının arkasındakinden iki kat sık bulunur.
:::

Bir sayım da aynı cevabı verir. Oyunu 600 kez oynayın. Araba yaklaşık 200 kez 1 numaralı kapının arkasındadır ve sunucu bunların yaklaşık 100'ünde 3 numaralı kapıyı açar. Araba yaklaşık 200 kez 2 numaralı kapının arkasındadır ve sunucu hepsinde 3 numaralı kapıyı açar. Yani sunucunun 3 numaralı kapıyı açtığı yaklaşık 300 oyunun yaklaşık 200'ünde araba 2 numaralı kapının arkasındadır.

::: pitfall pit:bay-host (Sunucunun kuralı önemlidir)
$\frac{2}{3}$ cevabı sunucunun kuralını kullanır: sunucu arabanın yerini bilir ve her zaman bir keçi gösterir. Bunun yerine, arabanın yerini bilmeyen bir sunucunun 2 ya da 3 numaralı kapıyı rastgele açtığını ve arkasında tesadüfen bir keçi çıktığını düşünün. O zaman $P(H \mid C_1) = \frac{1}{2}$ ve $P(H \mid C_2) = \frac{1}{2}$ olur ve şimdi $P(C_1 \mid H) = P(C_2 \mid H) = \frac{1}{2}$ çıkar. Sahnedeki aynı görüntü farklı anlamlara gelebilir. Bayes kuralını kullanmadan önce kanıtın nasıl ortaya çıktığını yazın.
:::

::: check chk:bay-causes
1. @ex:bay-phones örneğinde bir telefon arızalı değil. Telefonun 3 numaralı fabrikadan gelme olasılığını bulun.
2. Üç kutuda madenî paralar var. 1 numaralı kutuda iki altın para, 2 numaralı kutuda bir altın ve bir gümüş para, 3 numaralı kutuda iki gümüş para var. Rastgele bir kutu seçiyor ve içinden rastgele bir para alıyorsunuz. Para altın. Kutudaki öbür paranın da altın olma olasılığını bulun.
3. Üç kapı oyununu dört kapıyla oynayın: 1 numaralı kapıyı seçiyorsunuz ve arabanın yerini bilen sunucu, 2, 3 ve 4 numaralı kapılardan arkasında keçi olan birini rastgele açıyor. Diyelim ki 4 numaralı kapıyı açtı. $P(C_1 \mid H)$ ve $P(C_2 \mid H)$ değerlerini bulun.
:::
