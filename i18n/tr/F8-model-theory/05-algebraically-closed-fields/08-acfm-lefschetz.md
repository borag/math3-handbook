---
title: "p karakteristiğinden 0 karakteristiğine"
source: content/F8-model-theory/05-algebraically-closed-fields/08-acfm-lefschetz.md
source_hash: "0c5ffacd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Polinomlar hakkındaki bir cümle, ancak ve ancak sonlu sayıda asal dışında bütün $p$ asalları için $\mathbb{F}_p$'nin cebirsel kapanışı üzerinde doğruysa $\mathbb{C}$ üzerinde doğrudur. Bu, mantığın ispatladığı biçimiyle **Lefschetz ilkesi**dir (Lefschetz principle). F2 bunun birbirine denk dört biçimini ispatlar (@lem:dfn-lefschetz). Bu kısım ultraçarpımlarla beşinci bir biçim ekler, ilkenin neyi söylemediğine bir örnek verir ve dereceleri sınırlamak için ilkeyi kompaktlıkla birlikte kullanır.

## Beş biçim

Bu kısımda $\overline{\mathbb{F}_p}$, $\mathbb{F}_p$'nin bir cebirsel kapanışı, $\mathcal{P}$ de asalların kümesidir.

::: theorem thm:acfm-lefschetz (Lefschetz ilkesi)
$\mathcal{L}_{\mathrm{ring}}$'in her $\sigma$ cümlesi için şu ifadeler denktir.

1. $\mathbb{C} \models \sigma$.
2. $\operatorname{ACF}_0 \models \sigma$.
3. Her $p > N$ asalı için $\operatorname{ACF}_p \models \sigma$ olacak biçimde bir $N$ sayısı vardır.
4. Sonsuz sayıda $p$ asalı için $\operatorname{ACF}_p \models \sigma$.
5. $\mathcal{P}$ üzerindeki esas olmayan her $U$ ultrafiltresi için $\prod_{p \in \mathcal{P}} \overline{\mathbb{F}_p} / U \models \sigma$.
:::

::: proof
1-4. ifadeler @lem:dfn-lefschetz gereğince denktir. $L_U = \prod_p \overline{\mathbb{F}_p} / U$ olsun.

3'ten 5'e. Esas olmayan bir ultrafiltre hiçbir sonlu küme içermez (@prop:club-finite-principal), dolayısıyla sonlu tümleyenli her kümeyi içerir. 3 gereğince $\{p : \overline{\mathbb{F}_p} \models \sigma\}$ kümesi, sonlu tümleyenli $\{p : p > N\}$ kümesini içerir, dolayısıyla $U$'nun bir elemanıdır. @thm:lsk-los gereğince $L_U \models \sigma$ olur.

5'ten 2'ye. $\mathcal{P}$ üzerinde esas olmayan ultrafiltreler vardır (sonlu tümleyenli kümelerin filtresine uygulanan @thm:club-ultrafilter-exists). Bunlardan biri için $L_U$, @ex:ulpr-complex örneğindeki gibi @thm:lsk-los gereğince karakteristiği $0$ olan cebirsel kapalı bir cisimdir. Demek ki $L_U \models \operatorname{ACF}_0$ ve $L_U \models \sigma$ olur. $\operatorname{ACF}_0$ tam olduğundan (@cor:acfm-complete) ve $\neg \sigma$ onun bir sonucu olmadığından $\sigma$ onun bir sonucudur.
:::

5'ten 2'ye giden ispat tek bir ultrafiltre kullanır. Demek ki 5, esas olmayan bir $U$ için geçerliyse esas olmayan her $U$ için geçerlidir. @ex:ulpr-complex gereğince $L_U$, $\mathbb{C}$'ye izomorftur, çünkü $2^{\aleph_0}$ elemanı vardır (@thm:ulpr-size-countable) ve aynı karakteristikte ve aynı sayılamaz büyüklükte olan cebirsel kapalı cisimler izomorftur (@prop:mstr-spectra). @fig:acfm-bridge beş biçimi çizer.

::: figure fig:acfm-bridge {fig=f8-acfm-bridge width=0.95}
Bir asallar doğrusu üzerinde $\overline{\mathbb{F}_p}$ cisimleri ve uçta $\mathbb{C}$ cismi. Bütün $p > N$ için doğru olan bir cümle, esas olmayan her $U$ üzerindeki ultraçarpımda ve dolayısıyla $\mathbb{C}$'de doğrudur. Resim büyüklükleri göstermez: her $\overline{\mathbb{F}_p}$ sayılabilirdir, $\mathbb{C}$ ise değildir.
:::

::: example ex:acfm-lefschetz-limits (İlkenin söylemediği şey)
1. $\overline{\mathbb{F}_p}$'nin her elemanı $\mathbb{F}_p$ üzerinde cebirseldir, $\mathbb{C}$'nin ise aşkın elemanları vardır. Çelişki yoktur: “her eleman asal cisim üzerinde cebirseldir”, bütün polinomlar üzerinden sonsuz bir tikel evetlemedir ve hiçbir cümle bunu söylemez. $L_U$ içinde, $a_p$'nin $\mathbb{F}_p$ üzerindeki derecesi sonsuza giden bir $(a_p)$ dizisinin sınıfı $\mathbb{Q}$ üzerinde aşkındır. Gerçekten de $h \neq 0$, derecesi $e$ olan tam sayı katsayılı bir polinom olsun. Bütün büyük $p$'ler için $p$ modülünde $h$, derecesi en çok $e$ olan sıfırdan farklı bir polinomdur ve $a_p$ onun kökü değildir. Demek ki @thm:lsk-los gereğince $h$, bu sınıfta $0$ değildir.
2. “$x \mapsto x^3$ birebirdir” cümlesi, dönüşümün Frobenius dönüşümü olduğu $\overline{\mathbb{F}_3}$ içinde geçerlidir. $p \neq 3$ için $x^2 + x + 1$ polinomunun bir $\omega \neq 1$ kökü vardır, çünkü $\omega = 1$, $3 = 0$ verirdi. O zaman $\omega^3 = 1 = 1^3$ olur. Demek ki cümle, 3. ve 4. biçimlerin öngördüğü gibi, tek bir $p$ için doğrudur ve $\mathbb{C}$ içinde yanlıştır.
:::

## Kompaktlıkla sınırlar

Nullstellensatz, ortak sıfırı olmayan $f_1, \dots, f_r$ polinomlarının bir $1 = g_1 f_1 + \dots + g_r f_r$ sertifikası olduğunu söyler. Kompaktlık, $g_i$'lerin derecelerinin yalnızca problemin biçimine bağlı bir sınırı olduğunu gösterir.

::: corollary cor:acfm-degree-bound (Nullstellensatz için düzgün bir sınır)
1. Bütün $n, r, d \geq 1$ için şu özelliği taşıyan bir $D$ sayısı vardır. Her $K$ cismi ve derecesi en çok $d$ olan, $K$'nin bir $\overline{K}$ cebirsel kapanışı için $\overline{K}^n$ içinde ortak sıfırı bulunmayan bütün $f_1, \dots, f_r \in K[x_1, \dots, x_n]$ için, derecesi en çok $D$ olan ve $1 = g_1 f_1 + \dots + g_r f_r$ eşitliğini sağlayan $g_1, \dots, g_r \in K[x]$ vardır.
2. Bütün $n, r, d \geq 1$ için şu özelliği taşıyan $m \geq 1$ ve $D'$ sayıları vardır. $K$ bir cisim olsun ve $f, f_1, \dots, f_r \in K[x]$'in dereceleri en çok $d$ olsun. $f$, $f_i$'lerin $\overline{K}^n$ içindeki her ortak sıfırında $0$ ise derecesi en çok $D'$ olan ve $f^m = h_1 f_1 + \dots + h_r f_r$ eşitliğini sağlayan $h_i \in K[x]$ vardır.
:::

::: proof
1. Önce $K$ cebirsel kapalı olsun. $c$, $x$'e göre derecesi en çok $d$ olan $r$ tane $f_{c, i}$ polinomunun katsayıları için bir değişken sıralısı olsun. $\tau_D(c)$, derecesi en çok $D$ olan ve $\sum_i g_i f_{c, i} = 1$ eşitliğini sağlayan $g_1, \dots, g_r$ bulunduğunu söylesin. Bu bir formüldür: $g_i$'lerin katsayılarının var olduğunu ve $\sum_i g_i f_{c, i} - 1$'in, bunların ve $c$'nin bir polinomu olan her katsayısının $0$ olduğunu söyler. $D \leq D'$ ise $\tau_D(c) \rightarrow \tau_{D'}(c)$ her cisimde geçerlidir. $\zeta(c)$, $\neg \exists x \, \bigwedge_i f_{c, i}(x) = 0$ desin. Kompaktlığı dört adımda kullanırız.

*Yeni semboller:* $c$ sabitleri. *Cümleler kümesi:* $\Sigma = \operatorname{ACF} \cup \{\zeta(c)\} \cup \{\neg \tau_D(c) : D \geq 0\}$. Bunun modeli yoktur: bir modelde $f_{c, i}$'lerin ortak sıfırı yoktur, dolayısıyla @thm:acfm-nullstellensatz gereğince ürettikleri ideal halkanın tamamıdır ve $\tau_D(c)$ bir $D$ için geçerlidir. *Sonlu bir parça:* @thm:lsk-compactness gereğince bir sonlu parçanın modeli yoktur. Bu parça $\neg \tau_D(c)$'yi sonlu sayıda $D$ için içerir ve bu $D$'lerin en büyüğü için $\neg \tau_D(c)$ ötekileri gerektirir. Demek ki $\operatorname{ACF} \cup \{\zeta(c), \neg \tau_D(c)\}$'nin modeli yoktur. *Onu hangi model sağlar:* $c$ katsayıları $\zeta(c)$'yi sağlayan ve $\tau_D(c)$'yi sağlamayan cebirsel kapalı bir cisim böyle bir model olurdu. Demek ki $\operatorname{ACF} \models \forall c \, (\zeta(c) \rightarrow \tau_D(c))$ olur.

Şimdi $K$ herhangi bir cisim olsun ve $f_i$'lerin $\overline{K}^n$ içinde ortak sıfırı olmasın. İlk adım gereğince $\sum_i g_i f_i = 1$ olan ve derecesi en çok $D$ olan $g_i \in \overline{K}[x]$ vardır. Demek ki $g_i$'lerin katsayıları için kurulan doğrusal sistemin $\overline{K}$ içinde bir çözümü vardır. Sistemin katsayıları $K$ içindedir. Onun genişletilmiş matrisi üzerinde @alg:gauss-jordan algoritmasını çalıştırın. Çalıştırma yalnızca elemanlar üzerinde cisim işlemleri kullanır, dolayısıyla $K$ üzerinde ve $\overline{K}$ üzerinde aynıdır. Son sütun bir pivot sütunu değildir, çünkü orada bir pivot, $\overline{K}$ içinde çözümü olmayan bir $0 = 1$ satırı verirdi. Demek ki serbest değişkenlere $0$ verilip pivot sütunlarının değişkenleri çözülebilir ve $K$ içinde bir çözüm elde ederiz.

2. $f = 0$ ise $h_i = 0$ alın. $f \neq 0$ olsun. $D_1$, 1. maddenin $n + 1$ değişken, $r + 1$ polinom ve $d + 1$ derecesi için verdiği sayı olsun ve $m = \max(1, D_1)$ olsun. $f_1, \dots, f_r, 1 - t f$ polinomlarının $\overline{K}^{n + 1}$ içinde ortak sıfırı yoktur. Demek ki derecesi en çok $D_1$ olan $g_i \in K[x, t]$ ile $1 = \sum_i g_i f_i + g_0 (1 - t f)$ olur. @thm:acfm-nullstellensatz ispatındaki gibi $h_i = f^m g_i(x, 1/f)$ ile $f^m = \sum_i h_i f_i$ olur. $g_i = \sum_j g_{ij} t^j$ ise $h_i = \sum_j g_{ij} f^{m - j}$'nin derecesi en çok $D_1 + m d$'dir. Demek ki $D' = (d + 1) m$ işe yarar.
:::

İspatın ikinci adımı, $\overline{K}$ üzerindeki bir sertifikanın $K$ üzerinde bir sertifika verdiğini gösterir. Demek ki 1. madde bütün cisimler için Nullstellensatz'ı içerir: $K$ üzerinde olan ve $\overline{K}^n$ içinde ortak sıfırı bulunmayan polinomlar $K[x]$'i üretir. Kompaktlık $D$ için bir değer vermez. A7 cebirden gelen açık sınırları ifade eder; bunların arasında Kollár'ın “Sharp effective Nullstellensatz” makalesinden bir sınır da vardır [@kollar1988].

::: check chk:acfm-lefschetz
1. $\forall x \, \exists y \, (y^2 = x)$ cümlesi $\overline{\mathbb{F}_2}$ içinde doğru mudur? $\mathbb{C}$ içinde doğru mudur? Bu, teoremle uyuşur mu?
2. Sonucun 1. maddesi neden “$K$ içinde ortak sıfır yok” değil de “$\overline{K}$ içinde ortak sıfır yok” koşulunu gerektirir?
3. $n = 1$, $r = 2$ ve $d = 1$ için bütün cisimlerde işe yarayan en küçük $D$'yi bulun.
:::
