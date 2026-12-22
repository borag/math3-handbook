---
title: Özet
source: content/A5-galois-theory/03-ruler-compass/summary.md
source_hash: "5e212d9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir karmaşık sayının noktasına 0 ve 1'den cetvel ve pergelle ulaşılabiliyorsa bu sayı çizilebilirdir (@def:rcc-constructible-number). Bu, ancak ve ancak sayının gerçek ve sanal kısımları çizilebilir ise gerçekleşir (@prop:rcc-coordinates).
- Çizilebilir sayılar, $\mathbb{C}$'nin karekök almaya ve karmaşık eşlenik almaya göre kapalı bir alt cismini oluşturur (@prop:rcc-field).
- Bir doğrunun bir doğruyla kesişimi doğrusal bir denklemle, bir çemberle kesişimi ikinci dereceden bir denklemle bulunur. İki çember ortak kirişleri boyunca kesişir. Bu yüzden bir adım en çok bir karekök ekler ve yeni bir nokta $F(\sqrt d)$ üzerinde bulunur. Burada $d \in F$ olur (@prop:rcc-new-point-degree).
- Bir sayı, ancak ve ancak $\mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_n$ biçiminde bir ikinci dereceden genişlemeler kulesinin tepesinde yer alıyorsa çizilebilirdir (@thm:rcc-tower). Kule yasası gereğince bu sayının $\mathbb{Q}$ üzerindeki derecesi o zaman 2'nin bir kuvvetidir (@thm:rcc-wantzel).
- İndirgenemez bir kübiğin köklerinin hepsi 3. derecedendir ve bu kökler çizilebilir değildir (@thm:rcc-cube). Bu yüzden $\sqrt[3]{2}$ çizilebilir değildir ve hiçbir çizim küpün hacmini iki katına çıkarmaz.
- $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$ eşitliğine göre $2\cos 20^\circ$ sayısı, indirgenemez $x^3 - 3x - 1$ kübiğinin bir köküdür (@prop:rcc-cos20). Bu yüzden hiçbir çizim $60^\circ$'lik açıyı üçe bölmez (@thm:rcc-trisection). İşaretli bir cetvel onu üçe bölebilir, çünkü cetveli kaydırmak bir kübik denklemi çözer.
- Lindemann, $\pi$ sayısının aşkın olduğunu ispatladı. Bu yüzden $\sqrt\pi$ çizilebilir değildir ve hiçbir çizim daireyi kareleştirmez (@prop:rcc-squaring). Çizilebilir sayıların kümesi sayılabilirdir.
- $2\cos 72^\circ = \frac{\sqrt 5 - 1}{2}$ eşitliği beşgeni verir (@prop:rcc-pentagon). $2\cos\frac{2\pi}{7}$, indirgenemez $x^3 + x^2 - 2x - 1$ kübiğinin bir köküdür, bu yüzden yedigen çizilebilir değildir (@prop:rcc-heptagon).
- $p^a$ mertebesinden bir ilkel birim kökün derecesi $p^{a-1}(p - 1)$'dir (@lem:rcc-prime-power). Bu yüzden düzgün $n$-genin çizilebilmesi için $n = 2^k p_1 \cdots p_r$ olmalıdır. Burada $p_i = 2^{2^{m_i}} + 1$ sayıları birbirinden farklı Fermat asallarıdır (@thm:rcc-polygon-necessary). Bilinen Fermat asalları 3, 5, 17, 257 ve 65 537'dir. Koşul, $\varphi(n)$'nin 2'nin bir kuvveti olduğunu söyler ve 100'e kadar 24 $n$ değeri bu koşulu sağlar.
- 2'nin kuvveti olan bir derece yeterli değildir. $x^4 - x - 1$ polinomunun kökü 4. derecedendir ve çizilebilir değildir (@ex:rcc-quartic). Bunu yalnızca Bölüm 6'daki Galois grubu gösterebilir.
