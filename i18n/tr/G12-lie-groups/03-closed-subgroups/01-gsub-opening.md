---
title: "Simit üzerinde bir doğru"
source: content/G12-lie-groups/03-closed-subgroups/01-gsub-opening.md
source_hash: "104dcca6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T^2 = \mathbb{R}^2/\mathbb{Z}^2$ olsun. Bu, toplama altında bir Lie grubudur ve G4 onun doğrularıyla karşılaşmıştı (@prop:sie-dense-line). Bir $a$ gerçek sayısı için şunu tanımlayalım:
$$ L_a = \{ (t, at) \bmod \mathbb{Z}^2 : t \in \mathbb{R} \} . $$ {#eq:gsub-line}
Bu küme, $\mathbb{R}$'den $T^2$'ye giden $t \mapsto (t, at)$ homomorfizmasının görüntüsüdür, dolayısıyla bir alt gruptur. $L_a$'nın $(0, 0)$ başlangıcına ne zaman geri döndüğünü soruyoruz.

**Eğim $2/3$.** $(t, 2t/3)$ noktası ancak ve ancak $t$, $3$'ün bir katı ise $\mathbb{Z}^2$ içindedir. Demek ki $L_{2/3}$ bir çemberin görüntüsüdür. Doğru, birinci yönde $3$ kez ve ikinci yönde $2$ kez dolanır, sonra kapanır. Düzlemde bu, $(0, 0)$'dan $(3, 2)$'ye giden doğru parçasıdır, dolayısıyla uzunluğu $\sqrt{9 + 4} = \sqrt{13} \approx 3.606$'dır.

**Eğim $\sqrt 2$.** Şimdi $(t, \sqrt 2 \, t)$ yalnızca $t = 0$ için $\mathbb{Z}^2$ içindedir, çünkü $\sqrt 2$ rasyonel değildir. Doğru hiçbir zaman kapanmaz. $t = n$ anlarında, karenin sol kenarı olan $\{0\} \times \mathbb{R}/\mathbb{Z}$ çemberiyle, $1$ modülünde $n\sqrt 2$ yüksekliğinde kesişir. Bu yüksekliği $-1/2$ ile $1/2$ arasında bir sayı olarak yazıyoruz:

| $n$ | $1$ | $2$ | $5$ | $12$ | $29$ | $70$ |
| --- | --- | --- | --- | --- | --- | --- |
| yükseklik | $0.4142$ | $-0.1716$ | $0.0711$ | $-0.0294$ | $0.0122$ | $-0.0051$ |

::: example ex:gsub-closures (İki doğrunun kapanışları)
$L_{2/3}$ doğrusu kompakt bir çemberin görüntüsüdür, dolayısıyla kapalıdır.

$L_{\sqrt 2}$'nin kapanışı $T^2$'nin tamamıdır. Bir alt grubun $\bar L$ kapanışı bir alt gruptur, çünkü çarpım ve ters alma süreklidir. $1$ modülünde $n\sqrt 2$ yükseklikleri birbirinden farklıdır ve bir çember üzerindeki sonsuz çoklukta farklı nokta birbirine istenildiği kadar yaklaşır. Aralarındaki uzaklık $\varepsilon$'dan küçük olan iki tanesini alın. Bunların farkı, $0 < |s| < \varepsilon$ olmak üzere $(0, s) \in L_{\sqrt 2}$'dir. $(0, s)$'nin katları, $\{0\} \times \mathbb{R}/\mathbb{Z}$'nin her noktasına $\varepsilon$'dan daha çok yaklaşır. Demek ki $\bar L$ bu çemberi içerir. Her $t$ için $(t, \sqrt 2 \, t)$'yi de içerir, dolayısıyla ikisinin toplamını, yani $T^2$'yi içerir.
:::

Şimdi bölüm gruplarını oluşturun. $T^2/L_{2/3}$ grubu bir çemberdir: $T^2$'den $\mathbb{R}/\mathbb{Z}$'ye giden $(u, v) \mapsto 3v - 2u$ dönüşümü örtendir ve çekirdeği $L_{2/3}$'tür. Ama bölüm topolojisiyle $T^2/L_{\sqrt 2}$ bir uzay olarak işe yaramaz. $T^2$'nin, $L_{\sqrt 2}$'nin yan kümelerinin bir birleşimi olan bir açık kümesi ya boştur ya da her şeydir, çünkü her yan küme yoğundur. Demek ki bölüm uzayının sonsuz çoklukta noktası, ama yalnızca iki açık kümesi vardır.

Bu bölüm, bir $G$ Lie grubunun bir $H$ alt grubuyla ilgili iki soruyu yanıtlar.

1. $H$'nin kendisi, $G$'nin bir alt kümesi olarak sahip olduğu pürüzsüz yapıyla, ne zaman bir Lie grubudur?
2. Yan kümelerin $G/H$ kümesi ne zaman, $G$'nin üzerinde pürüzsüz olarak etki ettiği bir manifolddur?

İkisinin de yanıtı şudur: ancak ve ancak $H$ kapalı ise. $\mathfrak{g}$ cebiri bu farkı görmez. $L_{2/3}$ ve $L_{\sqrt 2}$ doğruları $\mathbb{R}^2$'nin $\mathbb{R}(1, 2/3)$ ve $\mathbb{R}(1, \sqrt 2)$ alt cebirlerine aittir ve $\mathbb{R}^2$ Lie cebirinin bir otomorfizması birini ötekine götürür.

::: check chk:gsub-opening
1. Eğimi $3/5$ olan doğru, kapanmadan önce simidin çevresinde her bir yönde kaç kez dolanır?
2. $L_{\sqrt 2}$'nin başlangıca en yakın dönüşünü hangi $n \le 12$ verir?
3. $T^2$'nin $\{ (t, 0) : t \in \mathbb{Q} \}$ alt grubu kapalı mıdır? Kapanışı nedir?
:::
