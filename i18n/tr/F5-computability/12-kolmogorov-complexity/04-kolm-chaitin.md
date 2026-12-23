---
title: Chaitin'in eksiklik teoremi
source: content/F5-computability/12-kolmogorov-complexity/04-kolm-chaitin.md
source_hash: "c710ccc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:kolm-uncomputable içindeki arama, $g$'nin değerleri yerine ispatlar üzerinde de yapılabilir. O zaman bir teorinin $C(x) > L$ önermesini yalnızca küçük $L$ için ispatlayabildiğini gösterir.

## Aritmetikte karmaşıklık

$\{ (n, L) : C(\mathrm{str}(n)) \le L \}$ kümesi, @prop:kolm-from-above gereğince h.s.'dir. @thm:ginc-ce-sigma-one gereğince $\mathcal{L}_A$'nın bir $\Sigma_1$ formülü olan $\eta(u, v)$, bu kümeyi $\mathfrak{N}$ içinde tanımlar. $\eta$'yı sabitleriz ve $\neg \eta(\bar{n}, \bar{L})$ cümlesini, $x = \mathrm{str}(n)$ için “$C(x) > L$” diye okuruz. Bu cümle ancak ve ancak $C(x) > L$ ise doğrudur.

::: theorem thm:kolm-chaitin (Chaitin'in eksiklik teoremi) {lean="none: Mathlib has no proof system for first order logic"}
$T \supseteq \mathsf{Q}$, $\mathcal{L}_A$ içinde, aksiyomlarının kümesi h.s. olan tutarlı bir teori olsun. Öyle bir $L_T$ sayısı vardır ki $T$, $L \ge L_T$ olan hiçbir $\neg \eta(\bar{n}, \bar{L})$ cümlesini ispatlamaz. Buna karşın, sonlu sayıda dizgi dışında bütün $x$ dizgileri için $C(x) > L_T$ olur.
:::

::: proof
Önce, $T$'nin her $\neg \eta(\bar{n}, \bar{L})$ teoreminin doğru olduğunu gösterelim. Yanlış olsaydı $\eta(\bar{n}, \bar{L})$ doğru bir $\Sigma_1$ cümlesi olurdu. Bu durumda $\mathsf{Q}$ onu ispatlardı (@thm:ginc-sigma-one-complete) ve $T$ de ispatlardı. O zaman $T$ tutarsız olurdu.

$T$'nin teoremleri h.s. bir küme oluşturur (@thm:cenum-theories). $M_T$ makinesi, $p$ girdisinde $L = \mathrm{num}(p)$ alsın, $T$'nin teoremlerini listelesin ve $m \ge L$ olan ilk $\neg \eta(\bar{n}, \bar{m})$ teoreminde dursun. Makine $\mathrm{str}(n)$ dizgisini yazdırır. $c_T = c_{M_T}$, @thm:kolm-invariance içindeki sabit olsun ve $L_T$, $L \ge \log_2(L + 1) + c_T$ koşulunu sağlayan en küçük $L$ olsun.

$T$'nin, $m \ge L_T$ olan bir $\neg \eta(\bar{n}, \bar{m})$ cümlesini ispatladığını varsayalım. O zaman $M_T$, $\mathrm{str}(L_T)$ girdisinde durur ve $T$'nin $m' \ge L_T$ olmak üzere $C(x) > m'$ önermesini ispatladığı bir $x$ dizgisini yazdırır. Birinci paragraf gereğince $C(x) > m' \ge L_T$ olur. Ama
$$ C(x) \le C_{M_T}(x) + c_T \le |\mathrm{str}(L_T)| + c_T \le \log_2(L_T + 1) + c_T \le L_T , $$
bu da bir çelişkidir. Son olarak, $C(x) \le L_T$ olan en çok $2^{L_T + 1} - 1$ dizgi vardır, çünkü her birinin uzunluğu en çok $L_T$ olan bir betimlemesi vardır.
:::

@fig:kolm-chaitin içindeki resim teoremi gösterir. Her $n$ uzunluğu için $C(x)$ değerleri $n + c$ doğrusunu aşmaz ve bunların yarısından fazlası $n - 1$ düzeyinin altına inmez (@thm:kolm-incompressible, $c = 1$ için). $T$'nin $C$ hakkındaki teoremlerinin hepsi $L_T$ doğrusunun altında kalır, oysa $C$'nin değerleri yukarı doğru devam eder.

::: figure fig:kolm-chaitin {fig=f5-kolm-chaitin width=0.9}
$C(x)$ değerleri, $n = |x|$ karşısında. Değerler $n + c$ doğrusunu aşmaz ve her uzunluktaki dizgilerin yarısından fazlası $n - 1$ doğrusunun altına inmez. Tutarlı ve h.s. bir $T \supseteq \mathsf{Q}$ teorisi “$C(x) > L$” önermesini yalnızca $L_T$ doğrusunun altında ispatlar. Bunun üstünde, “$C(x) > L_T$” biçimindeki her doğru önerme $T$ içinde ispatlanamaz.
:::

## İki tür eksiklik

Kleene'nin teoremi (@thm:ginc-undecidable), böyle her $T$ teorisinin bir cümleyi karara bağlanmamış bıraktığını gösterir. Chaitin'in teoremi ise bütün bir aile verir [@chaitin1974]: “$C(x) > L_T$” biçimindeki doğru $\Pi_1$ cümlelerinin hepsi, sonlu sayıda $x$ dışında her $x$ için bir tane, ispatlanamaz. Yani $T$, uzunluğu $L_T + 1$ ya da daha fazla olan hiçbir dizgi için onun sıkıştırılamaz olduğunu ispatlamaz.

Kleene'nin Bölüm 9'daki ispatı, Bölüm 8'deki özyinelemeli ayrılamaz kümelerden (@thm:cenum-inseparable) başlar. Chaitin'inki ise Berry paradoksundan başlar. $L_T$, $T$'nin aksiyomlarındaki bilginin tam miktarı olarak okunmamalıdır. Bu sayı $U$'ya, $\eta$'ya ve teoremleri listeleyen programa bağlıdır.

::: check chk:kolm-chaitin
1. İspat, $T$'nin $\mathsf{Q}$'yu içerdiğini nerede kullanıyor?
2. $L_T > 3$ ise $T$ bir $x$ için $C(x) > 3$ önermesini ispatlayabilir mi?
3. $M_T$, karmaşıklığının $L_T$'nin üstünde olduğunu $T$'nin ispatladığı bir dizgiyi arar. Bu neden $T$'yi tutarsız yapmaz?
:::
