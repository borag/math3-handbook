---
title: P-değerleri
source: content/P2-statistics/06-hypothesis-tests/02-hyt-p-values.md
source_hash: "9b42f867"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

0.05 düzeyindeki bir test yalnızca bir bit verir: reddet ya da reddetme. İki çalışmanın ikisi de reddedebilir; birinde istatistik kritik değeri ancak aşmıştır, ötekinde çok aşmıştır. p-değeri bu bilgiyi korur. Verinin sıfır hipotezini reddettiği en küçük düzeydir.

Bu kısım boyunca $T$ test istatistiğinin büyük değerleri $H_0$ aleyhinedir ve testlerin bölgeleri $R_c = \{T \ge c\}$ biçimindedir.

::: definition def:hyt-p-value (P-değeri)
$t$, $T$'nin gözlenen değeri olsun. Verinin **p-değeri** (p-value) şu sayıdır:
$$ p(t) = \sup_{\theta \in \Theta_0} P_\theta(T \ge t) . $$
Basit bir $\Theta_0 = \{\theta_0\}$ sıfır hipotezi için bu, $H_0$ altında $T$'nin gözlenenden en az o kadar uç bir değer alma olasılığıdır.
:::

::: lean def:hyt-p-value
:::

S22, p-değeriyle sıfır hipotezi doğruysa gözlenen kadar uç bir sonucun olasılığı olarak tanışmıştı. Buradaki tanım, bileşik bir sıfır hipotezini ele alan supremumu ekler.

p-değeri, verinin sıfır hipotezini reddettiği en küçük düzeydir. $R_c$ bölgeli testin büyüklüğü $\alpha(c) = \sup_{\Theta_0} P_\theta(T \ge c)$ olur ve bu, $c$'nin artmayan bir fonksiyonudur. Veri, $\alpha(c) \le \alpha$ olan bir $c$ için $t \ge c$ ise $\alpha$ düzeyinde reddeder. $c = t$ seçimi hâlâ reddeden en büyük seçimdir ve büyüklüğü $\alpha(t) = p(t)$'dir. Demek ki veri, ancak ve ancak $p(t) \le \alpha$ ise $\alpha$ düzeyinde reddeder.

::: example ex:hyt-coin (Bir madenî para)
Bir madenî para 20 atışta 15 kez tura geliyor. Para turaya doğru yanlı mı? $X$ tura sayısı olsun; $X$, parametreleri 20 ve $p$ olan binom dağılımına sahiptir. $H_0 : p \le \frac12$ hipotezini $H_1 : p > \frac12$ karşısında test edin. Her $c$ için $P_p(X \ge c)$, $p$ arttıkça artar. Bu yüzden $p \le \frac12$ üzerindeki supremum $p = \frac12$'de alınır:
$$ p(15) = \sum_{k=15}^{20} \binom{20}{k} 2^{-20} = \frac{21700}{1048576} = 0.0207 . $$
Veri $\%5$ düzeyinde reddeder, $\%1$ düzeyinde reddetmez. Soru “para hilesiz mi?” olsaydı 10'un çok altındaki değerler de $H_0$ aleyhine sayılırdı. Dağılım $p = \frac12$ altında simetrik olduğundan iki yönlü p-değeri kuyruğu ikiye katlar: $0.0414$.
:::

`examples/P2/hypothesis` içindeki `BinomialUpper` fonksiyonu, $P(X \ge k)$ değerini düzenlileştirilmiş eksik beta fonksiyonundan, $k$ üzerinden toplam almadan hesaplar.

## p-değerinin dağılımı

p-değeri verinin bir fonksiyonu olan bir istatistiktir, dolayısıyla bir dağılımı vardır. Sıfır hipotezi doğruyken bu dağılım düzgündür ya da 1'e doğru düzgünden daha fazla yayılmıştır.

::: theorem thm:hyt-p-uniform (Sıfır hipotezi altında p-değerleri)
Her $\theta \in \Theta_0$ ve her $u \in [0, 1]$ için şu geçerlidir:
$$ P_\theta\bigl(p(T) \le u\bigr) \le u . $$
$\Theta_0 = \{\theta_0\}$ ise ve $T$'nin $\theta_0$ altındaki dağılım fonksiyonu sürekli ise $p(T)$, $\theta_0$ altında $[0, 1]$ üzerinde düzgün dağılıma sahiptir.
:::

::: proof
$\theta \in \Theta_0$ sabit olsun ve $G(t) = P_\theta(T \ge t)$ olsun. Her $t$ için $p(t) \ge G(t)$ olduğundan $\{p(T) \le u\}$ olayı $\{G(T) \le u\}$ içinde yer alır ve $P_\theta(G(T) \le u) \le u$ göstermek yeterlidir. $u = 1$ için gösterilecek bir şey yoktur, o hâlde $u < 1$ olsun.

$G$ artmayandır ve $t \to -\infty$ iken $G(t) \to 1$ olur. Bu yüzden $A = \{t : G(t) \le u\}$ kümesi ya boştur ya da $t^* = \inf A$ uç noktalı, sağa doğru bir yarı doğrudur. $A$ boşsa olasılık 0'dır. $t^* \in A$ ise $A = [t^*, \infty)$ ve $P_\theta(T \in A) = G(t^*) \le u$ olur. $t^* \notin A$ ise $A = (t^*, \infty)$ olur ve $P_\theta(T > t^*)$, $s$ değeri $A$ içinde $t^*$'a azalarak yaklaşırken $G(s)$'in limitidir; bu da en çok $u$ olan sayıların limitidir.

Şimdi $T$'nin $\theta_0$ altında sürekli bir $F$ dağılım fonksiyonu olsun ve $0 < u < 1$ alalım. O zaman $G = 1 - F$ süreklidir ve $-\infty$ ile $+\infty$'da limitleri 1 ve 0'dır. Bu yüzden $A$ boş değildir, $A = [t^*, \infty)$ kapalıdır ve $t^*$'ın solunda $G > u$ olduğundan süreklilik $G(t^*) = u$ verir. Dolayısıyla her $u \in (0, 1)$ için $P_{\theta_0}(p(T) \le u) = G(t^*) = u$ olur; bu da düzgün dağılımdır.
:::

::: lean thm:hyt-p-uniform
:::

İkinci iddia, P1'deki kantil dönüşümünün başka bir biçimidir: $F$ sürekli olduğunda $F(T)$ düzgündür (@thm:quantile-transform) ve $p(T) = 1 - F(T)$'dir. Birinci iddia, $p \le \alpha$ iken reddeden bir testin, kesikli olsun olmasın her modelde $\alpha$ düzeyinde olduğunu söyler. @fig:hyt-p-uniform içindeki resim, p-değerinin dağılımını sıfır hipotezi altında ve bir alternatif altında gösterir.

::: figure fig:hyt-p-uniform {fig=p2-hyt-p-uniform width=1}
Tek yönlü z testinin, sabit bir tohumla simüle edilmiş 10 000 p-değerinin histogramları. Solda: $Z \sim \mathcal N(0, 1)$, yani sıfır hipotezi; histogram düzdür. Sağda: $Z \sim \mathcal N(2, 1)$; p-değerleri 0'ın yakınında toplanır ve bunların $\%64$'ü 0.05'in altındadır. Bu, $\Phi(2 - 1.645) = 0.639$ gücüdür.
:::

Bir alternatif altında p-değerinin dağılımı 0'a doğru kayar ve $p \le 0.05$ olma olasılığı, testin 0.05 düzeyindeki gücüdür.

Kesikli bir istatistik için eşitsizlik çoğu $u$ değerinde kesindir. $X$, parametreleri 10 ve $\frac12$ olan binom dağılımına sahip olsun. $P(X \ge k)$ p-değerleri yalnızca on bir değer alır ve bunların en çok 0.05 olan en büyüğü $P(X \ge 9) = 0.0107$'dir. Yani $p \le 0.05$ iken reddeden bir testin büyüklüğü 0.0107'dir; düzeyinin çok altındadır. @sec:hyt-neyman-pearson bu farka geri döner.

## p-değerinin söylemedikleri

2016'da Amerikan İstatistik Derneği, p-değerleri hakkında altı ilkeden oluşan bir bildiri yayımladı [@wasserstein2016]. İkinci ilke, p-değerinin incelenen hipotezin doğru olma olasılığını ölçmediğini söyler. Verinin rastlantıdan doğmuş olma olasılığını da ölçmez. Üçüncü ilke, kendi sözleriyle, kararların “yalnızca bir p-değerinin belirli bir eşiği geçip geçmemesine dayanmaması gerektiğini” söyler. Beşinci ilke, p-değerinin bir etkinin büyüklüğünü ya da bir sonucun önemini ölçmediğini söyler. Altıncı ilke şöyledir: “p-değeri tek başına bir model ya da hipotez hakkında iyi bir kanıt ölçüsü sunmaz.”

Bu ilkeler tanımdan çıkar. p-değeri, $H_0$ altında hesaplanan, veri hakkında bir olasılıktır; $H_0$ hakkında bir olasılık değildir. Aynı etki, daha çok veriyle daha küçük bir p-değeri verir.

::: pitfall pit:hyt-p-not-probability (p-değeri, sıfır hipotezinin doğru olma olasılığı değildir)
Bir alanın 1000 hipotezi test ettiğini, bunların 900'ünün doğru sıfır hipotezi, 100'ünün yanlış olduğunu ve testlerin düzeyinin 0.05, gücünün 0.5 olduğunu varsayın. Yaklaşık 45 doğru sıfır hipotezi ve 50 yanlış sıfır hipotezi reddedilir. Böylece 95 retten 45'i, yani $\%47$'si yanlıştır; oysa her birinde $p \le 0.05$'tir. Reddedilen bir sıfır hipotezinin doğru olma olasılığı, başlangıçta kaç sıfır hipotezinin doğru olduğuna bağlıdır ve p-değeri bunu bilmez. Bölüm 7 bu tür olasılıkları bir önsel ile hesaplar.
:::

::: check chk:hyt-p-values
1. Bir zar 30 atışın 9'unda 6 geliyor. $H_0 : p = \frac16$ hipotezinin $p > \frac16$ karşısındaki p-değerini bir toplam olarak yazın ve hangi kuyruğu kullandığını söyleyin.
2. $H_0$ altında $T$ istatistiği $\mathcal N(0, 1)$ dağılımına sahip ve test büyük $T$ için reddediyor. $t = 2.1$ için p-değerini verin. $T \sim \mathcal N(1, 1)$ iken $p(T)$'nin dağılımını bir dağılım fonksiyonu olarak verin.
3. On bağımsız çalışmanın her biri doğru bir sıfır hipotezini 0.05 düzeyinde test ediyor. En az birinin $p \le 0.05$ bildirme olasılığı nedir?
:::
