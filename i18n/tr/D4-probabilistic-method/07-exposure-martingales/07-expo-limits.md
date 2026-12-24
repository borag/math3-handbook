---
title: "Martingallerin durduğu yer"
source: content/D4-probabilistic-method/07-exposure-martingales/07-expo-limits.md
source_hash: "e2e0bd7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırlı farklar eşitsizliği, bir fonksiyonun beklenen değeri etrafındaki yayılımını sınırlar. Beklenen değerin nerede olduğunu söylemez. $\chi(G(n, 1/2))$ için $\sqrt{n}$ büyüklüğünde bir pencere verir, oysa değer $n/(2 \log_2 n)$'ye yakındır. Değeri bulmak için Bollobás [@bollobas1988], büyüklüğü, $2 \log_2 n$'ye yakın bir $k$ olan ayrıt ayrık kliklerin en büyük sayısı $Y$'nin açığa çıkarma martingalini kullandı. $Y$ ayrıt Lipschitz'dir, dolayısıyla $\mathbb{E} Y$ büyük olduğunda, büyüklüğü $k$ olan hiçbir klik bulunmaması olasılığı en çok $e^{-n^{2 - o(1)}}$'dir. $\mathbb{E} Y$ için alt sınır, bir alt kuyruk için bir sınır gerektirir; bu, Janson eşitsizliği üzerine olan Bölüm 9'un konusudur.

İkinci bir sınırlama, en kötü durumdaki Lipschitz sabitidir. Bir ayrıt değiştiğinde üçgenlerin sayısı $n - 2$'ye kadar değişebilir, ama seyrek bir çizgede tipik bir ayrıt az sayıda üçgende bulunur. Kim ve Vu [@kimvu2000], bağımsız değişkenlerin polinomları için, değişkenlerin beklenen etkileri cinsinden bir yoğunlaşma ispatladı; sınırları, seyrek rastgele çizgelerdeki alt çizge sayımlarına uygulanır.

Bu bölüm entropi yöntemini, Efron-Stein ve Poincaré eşitsizliklerini, logaritmik Sobolev eşitsizliklerini ve Gauss yoğunlaşmasını ele almadı. P8 Yüksek Boyutlu Olasılık bunları, genel bir çarpım uzayındaki Talagrand eşitsizliğiyle [@talagrand1995] birlikte ele alır.

::: check chk:expo-limits
1. $n = 10^6$ için $\chi(G(n, 1/2))$'nin penceresinin yarı genişliği $\sqrt{n}$'yi $n/(2 \log_2 n)$ ile karşılaştırın.
2. $p = n^{-1/2}$ ile $G(n, p)$'de verilen bir ayrıtı içeren üçgenlerin beklenen sayısı kaçtır ve en kötü durum nedir?
:::
