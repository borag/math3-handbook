---
title: Yanlış keşif oranı
source: content/P7-mathematical-statistics/09-multiple-testing/04-mltp-bh.md
source_hash: "16af81c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın oranı, yanlış sonuçların ortalama payını ölçer ve artan aşamalı bir yöntem onu denetler.

## Yanlış sonuçların payı

::: definition def:mltp-fdr (Yanlış keşif oranı)
Bir kural $R$ hipotez reddetsin ve bunların $V$ tanesi doğru olsun. $\frac{V}{\max(R, 1)}$ sayısına kuralın **yanlış keşif payı** (false discovery proportion) denir. Bunun ortalaması kuralın **yanlış keşif oranı**dır (false discovery rate).
:::

Hiçbir şey reddedilmezse pay $0$'dır. Payı kimse göremez, çünkü $V$ bilinmez. En çok $\mathbf{1}\{V \ge 1\}$'dir, dolayısıyla yanlış keşif oranı en çok aile bazında hata oranı kadardır. Bütün hipotezler doğruysa iki oran eşittir (@exr:mltp-all-true).

## Benjamini ve Hochberg'in kuralı

::: algorithm alg:mltp-bh (Benjamini-Hochberg)
Girdi: $p_1, \ldots, p_m$ p-değerleri ve bir $0 < q \le 1$ düzeyi. Çıktı: reddedilen hipotezlerin kümesi.

1. p-değerlerini sıralayın: $p_{(1)} \le \cdots \le p_{(m)}$.
2. $p_{(k)} \le \frac{q k}{m}$ olan en büyük $k$'yi bulun. Böyle bir $k$ yoksa hiçbir şeyi reddetmeyin.
3. En küçük $k$ p-değerinin hipotezlerini reddedin.
:::

$c_k = \frac{q k}{m}$ ile, yani Simes testindeki sayılarla artan aşamalı yönteme **Benjamini-Hochberg yöntemi** (Benjamini-Hochberg procedure) denir. @eq:mltp-cut gereğince $p_i \le \frac{q R}{m}$ olan hipotezleri reddeder.

On beş p-değeri ve $q = 0.05$ için dördüncü kritik sayı $0.0133$'tür ve $0.0095$ onun altındadır (@fig:mltp-fifteen). Sonraki bütün p-değerleri kendi kritik sayılarının üstündedir, örneğin $0.0201 > 0.0167$'dir. Demek ki kural dört sonuç bırakır.

::: theorem thm:mltp-bh (Benjamini ve Hochberg) {lean="none: not in Mathlib"}
$m_0$ doğru p-değeri birbirinden bağımsız olsun ve doğru olanların vektörü ötekilerin vektöründen bağımsız olsun. $0 < q \le 1$ olsun.

1. Doğru p-değerleri $[0, 1]$ üzerinde düzgün dağılımlıysa @alg:mltp-bh yönteminin yanlış keşif oranı $\frac{q \, m_0}{m}$'ye eşittir.
2. Yalnızca bütün $t \in [0, 1]$ için $P(p_i \le t) \le t$ koşulunu sağlıyorlarsa bu oran en çok $\frac{q \, m_0}{m}$'dir.
:::

Öteki p-değerlerinin ortak dağılımı herhangi bir dağılım olabilir. Demek ki, hangi hipotezler doğru ve etkiler ne kadar büyük olursa olsun, oran en çok $q$'dur.

::: proof
$i \in I_0$ olsun ve $R_i$, $p_i$'nin yerine $0$ koyarsak elde edilen ret sayısı olsun. O zaman $R_i \ge 1$, öteki p-değerlerinin bir fonksiyonudur. Şunu iddia ediyoruz:
$$ H_i \text{ reddedilir} \iff p_i \le \frac{q R_i}{m} , \qquad \text{ve o zaman } R = R_i . $$ {#eq:mltp-leave-one}

Değeri $0$ yapmak $R$'yi ancak artırabilir, dolayısıyla $R \le R_i$'dir. $H_i$ reddediliyorsa $p_i \le \frac{q R}{m} \le \frac{q R_i}{m}$'dir. Tersine, $p_i \le \frac{q R_i}{m}$ olsun. Değişiklikten sonra $R_i$ p-değeri en çok $\frac{q R_i}{m}$'dir, değişiklikten önce de aynı p-değerleri öyleydi. Demek ki $R \ge R_i$'dir, buradan $R = R_i$ olur ve $H_i$ reddedilir.

İddia gereğince yanlış keşif payı şudur:
$$ \frac{V}{\max(R, 1)} = \sum_{i \in I_0} \frac{1}{R_i} \, \mathbf{1} \Big\{ p_i \le \frac{q R_i}{m} \Big\} . $$ {#eq:mltp-fdp-sum}
$p_i$ değişkeni $R_i$'den bağımsızdır ve $\frac{q R_i}{m} \le 1$'dir. Demek ki düzgün dağılımlı $p_i$ için bir terimin $R_i$ verildiğinde ortalaması $\frac{1}{R_i} \cdot \frac{q R_i}{m} = \frac{q}{m}$'dir. Madde 2'de en çok $\frac{q}{m}$'dir. $m_0$ terim vardır.
:::

## Martingalle ikinci bir ispat

Bir $t$ kesim noktası için $R(t)$ en çok $t$ olan p-değerlerinin sayısı, $V(t)$ de bunların arasındaki doğru p-değerlerinin sayısı olsun. Düzgün dağılımlı p-değerleri için $m_0 t \le m t$ yanlış sonuç bekleriz. Demek ki
$$ \frac{m t}{\max(R(t), 1)} $$ {#eq:mltp-estimated-rate}
$t$ kesim noktasındaki yanlış sonuçların payının ihtiyatlı bir kestirimidir. Kural, $T = \frac{q}{m} \max(R, 1)$'e kadar olan bütün p-değerlerini reddeder; bu, kestirimin en çok $q$ olduğu en büyük kesim noktasıdır (@fig:mltp-process).

::: figure fig:mltp-process {fig=p7-mltp-process width=1.0 panels=2}
$q = 0.1$ için, $80$'i doğru hipotez ve $20$'si üç standart hatalık etki olan $100$ tek yönlü testle simüle edilmiş bir çalışma. (a) paneli $R(t)$'yi (üstteki basamaklar) ve $V(t)$'yi (alttaki basamaklar) gösterir. Kesikli çizgi, $R = 22$ ve $V = 2$ olan $T = 0.022$ kesim noktasını belirtir. (b) paneli, @eq:mltp-estimated-rate ile kestirilen oranı (testere dişli), yanlış sonuçların gerçek payını (siyah) ve $q$ düzeyini (kesikli) gösterir.
:::

::: proof
@thm:mltp-bh teoreminin 1. maddesini yeniden ispatlarız. $u_0 = 1$ olsun ve $u_n = \frac{q (m + 1 - n)}{m}$, $1 \le n \le m$ için, kritik sayıları yukarıdan aşağıya dolaşsın. $\mathcal{F}_n$, $i \notin I_0$ olan bütün $p_i$'lerin ve $i \in I_0$ olan bütün $\max(p_i, u_n)$'lerin ürettiği σ-cebir olsun. $n$ ile birlikte büyür ve $R(u_n)$ ile $V(u_n)$'yi bilir.

$M_n = \frac{V(u_n)}{u_n}$ olsun. $\mathcal{F}_n$ verildiğinde, en çok $u_n$ olan doğru bir p-değeri $[0, u_n]$ üzerinde düzgün dağılımlıdır, dolayısıyla en çok $u_{n+1}$ olma olasılığı $\frac{u_{n+1}}{u_n}$'dir. Buradan şu çıkar:
$$ E[V(u_{n+1}) \mid \mathcal{F}_n] = \frac{u_{n+1}}{u_n} \, V(u_n) , \qquad E[M_{n+1} \mid \mathcal{F}_n] = M_n . $$
Demek ki $(M_n)$ bir martingaldir. $\tau$, $R(u_n) \ge m + 1 - n$ olan ilk $n \ge 1$ olsun; böyle bir $n$ yoksa $\tau = m$ olsun. Bu, $\tau \le m$ olan bir durma zamanıdır.

$R \ge 1$ ise, artan aşamalı yöntemin tanımı gereğince $\tau = m + 1 - R$ ve $u_\tau = \frac{q R}{m}$'dir. Demek ki $V = V(u_\tau)$'dur ve şu sağlanır:
$$ \frac{V}{\max(R, 1)} = \frac{q}{m} \cdot \frac{V(u_\tau)}{u_\tau} = \frac{q}{m} \, M_\tau . $$
$R = 0$ ise $u_m = \frac{q}{m}$'yi aşmayan p-değeri yoktur ve iki taraf da $0$'dır. @thm:mart-optional-stopping teoreminin 1. maddesi gereğince $E M_\tau = E M_0 = m_0$'dır.
:::

## Oranın söylemediği

::: pitfall pit:mltp-one-result (Düzey, tek bir sonuç hakkında bir ifade değildir)
Listedeki en büyük p-değerine ait sonuç için hata olasılığı $q$'nun çok üstünde olabilir. Kısım 9.7'de, oranı $0.1$ olan ve bu olasılığın $0.354$ olduğu bir liste göreceğiz.
:::

::: example ex:mltp-subset (Listenin seçilmiş bir parçası)
$m = 20$ ve $q = 0.05$ olsun. On hipotez yanlıştır ve p-değerleri her zaman $0$'dır. Öteki on hipotez doğrudur ve p-değerleri bağımsız ve düzgün dağılımlıdır. @thm:mltp-bh gereğince oran $0.025$'tir. Bir okur yalnızca on doğru hipoteze, belki de onu ilgilendiren on gene bakıyor. Bu parçada her sonuç yanlıştır. Doğru bir hipotez, p-değeri $\frac{0.05 \cdot 11}{20} = 0.0275$'in altında olduğunda reddedilir, çünkü öteki on hipotez her durumda reddedilir. Demek ki bu parçanın oranı en az $1 - 0.9725^{10} = 0.243$'tür.
:::

::: check chk:mltp-bh
1. @alg:mltp-bh yöntemini $0.01$, $0.03$, $0.04$ değerlerine $q = 0.05$ ile uygulayın. Holm yöntemiyle karşılaştırın.
2. Bir çalışma $q = 0.1$ ile $40$ hipotez reddediyor. “Bu sonuçların en çok dördü yanlıştır.” Bu cümlede yanlış olan nedir?
3. Birinci ispatta, $p_i$'nin öteki p-değerlerinden bağımsız olduğunu nerede kullanırız?
:::
