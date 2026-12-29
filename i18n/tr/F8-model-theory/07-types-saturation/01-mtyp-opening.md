---
title: Rasyonel doğrudaki ve gerçek sayılar cismindeki boşluklar
source: content/F8-model-theory/07-types-saturation/01-mtyp-opening.md
source_hash: "9cfe458f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılıştaki soru, $\sqrt{2}$'nin rasyonel doğrunun neresinde durduğuydu. Bu kısım cevabı bir formül kümesi olarak yazar, aynı türden başka kümeler bulur ve bölümün cevapladığı soruları ifade eder. Bölüm 1'deki gibi, bir $a$ parametresinin $c_a$ sabiti yerine $a$ yazarız.

## İkinin karekökündeki boşluk

$(\mathbb{Q}, <)$ sıralamasında $\Sigma(x)$ şu formüllerin kümesi olsun:
$$ q < x \quad \text{şunlar için: } q \in \mathbb{Q} \text{, öyle ki } q \leq 0 \text{ ya da } q^2 < 2, \qquad x < r \quad \text{şunlar için: } r \in \mathbb{Q} \text{, öyle ki } r > 0 \text{ ve } r^2 > 2 . $$
Her formülün $\mathbb{Q}$'dan bir parametresi ve serbest $x$ değişkeni vardır.

*$\Sigma$'nın her sonlu parçasının $\mathbb{Q}$ içinde bir çözümü vardır.* Sonlu bir parça, sonlu sayıda $q$ alt sınırından ve $r$ üst sınırından söz eder. $q_0$ alt sınırların en büyüğü, $r_0$ üst sınırların en küçüğü olsun. O zaman $q_0 < \sqrt{2} < r_0$ olduğundan $q_0 < r_0$ olur. Sıralama yoğundur, dolayısıyla $q_0$ ile $r_0$ arasında bir rasyonel sayı vardır ve bu sayı sonlu parçayı sağlar. Parçada alt sınır ya da üst sınır yoksa, sıralamanın uç noktası olmadığını kullanın.

*Hiçbir rasyonel sayı $\Sigma$'nın tamamını sağlamaz.* $s \in \mathbb{Q}$ olsun. O zaman $s^2 \neq 2$ olur. $s \leq 0$ ya da $s^2 < 2$ ise $s < x$, $\Sigma$ içindedir ve $s$ onu sağlamaz. Aksi hâlde $s > 0$ ve $s^2 > 2$ olur, dolayısıyla $x < s$, $\Sigma$ içindedir ve $s$ yine onu sağlamaz.

Demek ki $\Sigma$, sıralamada, sıralamanın doldurmadığı bir yeri betimler. $(\mathbb{R}, <)$ içinde $\sqrt{2}$ sayısı $\Sigma$'nın tamamını sağlar. Yoğun sıralamalarda niceleyici eleme olduğundan $(\mathbb{Q}, <)$'nun $(\mathbb{R}, <)$ içine içerme dönüşümü elemanterdir (@thm:dfn-dlo-qe, @prop:qelm-elementary). Demek ki bir elemanter genişleme boşluğu doldurur.

## Gerçek doğrunun açık bıraktığı boşluklar

Gerçek doğru bu türden her boşluğu doldurmaz. $\Sigma_0(x)$ şu formüllerin kümesi olsun:
$$ 0 < x \qquad \text{ve} \qquad x < r \quad \text{şunlar için: } r \in \mathbb{Q} \text{, öyle ki } r > 0 . $$
Her sonlu parçanın $\mathbb{Q}$ içinde bir çözümü vardır: küçük bir pozitif sayı. Hiçbir gerçek sayı $\Sigma_0$'ın tamamını sağlamaz, çünkü bir $s > 0$ gerçek sayısı en az bir pozitif rasyonel $r$ sayısından büyüktür ve o zaman $x < r$'yi sağlamaz.

$(\mathbb{Q}, <)$'nun bir elemanter genişlemesi bu boşluğu da doldurur. $\mathbb{Q} \times \mathbb{Q}$'yu birinci koordinata göre, birinci koordinatlar eşit olduğunda da ikinciye göre sıralayın. Bu sıralama yoğundur ve uç noktası yoktur. $q \mapsto (q, 0)$ dönüşümü bir gömmedir, dolayısıyla aynı iki sonuç gereğince elemanterdir. $(0, 1)$ elemanı $(0, 0)$'ın üstünde ve $r > 0$ olan her $(r, 0)$'ın altındadır. Demek ki $\Sigma_0$'ı sağlar.

$(\mathbb{R}, +, -, \cdot, 0, 1, <)$ sıralı cisminde hiç parametreye ihtiyacımız yoktur. $n$ tane $1$ terimli $1 + \dots + 1$ terimi için $\underline{n}$ yazın. Şöyle olsun:
$$ \Pi(x) = \{\underline{n} < x : n \in \mathbb{N}\} . $$
Her sonlu parçanın $\mathbb{R}$ içinde bir çözümü vardır: en büyük $n$'den büyük bir sayı. Hiçbir gerçek sayı $\Pi$'nin tamamını sağlamaz, çünkü gerçek sayılar Arşimetçidir. Bölüm 3, $\mathbb{R}$'nin sonsuz büyük elemanları olan elemanter genişlemelerini ultrakuvvet olarak kurdu. Kısım 7.2, kompaktlığın bu türden her formül kümesi için böyle bir genişleme verdiğini gösterir.

## Bütün elemanlar üzerindeki boşluklar ve sorular

Her sonsuz $\mathfrak{M}$ yapısında $\{x \neq a : a \in M\}$ kümesinin her sonlu parçasının bir çözümü vardır, kümenin bütününün ise $M$ içinde çözümü yoktur. Demek ki bir yapıdan yalnızca, elemanlarının sayısından daha az parametre üzerindeki boşlukları doldurmasını isteyebiliriz. Rasyonel sıralama sonlu kümeler üzerindeki boşlukları doldurur, gerçek sıralama ise $\Sigma_0$ nedeniyle sayılabilir $\mathbb{Q}$ kümesi üzerinde bunu başaramaz. Buradan üç soru çıkar.

1. Hangi formül kümeleri bir elemanter genişlemenin bir elemanını betimler? Kısım 7.2 bunu cevaplar.
2. Her yapının, genişlemeden küçük kümeler üzerindeki bütün boşlukları dolduran bir elemanter genişlemesi var mıdır? Kısım 7.5 ve 7.7'ye bakın.
3. Aynı büyüklükte böyle iki yapı izomorf mudur? Kısım 7.6 bunu elemanter denk yapılar için ispatlar ve bu, Cantor teoremini (@thm:dfn-cantor) yeniden verir.

::: check chk:mtyp-opening

1. $\mathbb{Q}$ üzerinde, $\pi$'nin $(\mathbb{Q}, <)$ içindeki yerini betimleyen bir formül kümesi yazın. $\pi$'nin rasyonel olmadığını kullanabilirsiniz.
2. $\Pi$'nin sonlu bir parçasını ve onun gerçek bir çözümünü verin. $\Pi$'nin neden $\mathbb{R}$ içinde çözümü yoktur?
3. $(\mathbb{Z}, <)$ içinde $\{0 < x\} \cup \{x < n : n \in \mathbb{Z}, n > 0\}$ kümesinin her sonlu parçasının $\mathbb{Z}$ içinde bir çözümü var mıdır?
:::
