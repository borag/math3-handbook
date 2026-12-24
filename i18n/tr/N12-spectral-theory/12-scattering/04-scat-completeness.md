---
title: "Asimptotik tamlık"
source: content/N12-spectral-theory/12-scattering/04-scat-completeness.md
source_hash: "b58158ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:scat-intertwining gereğince $\Omega_\pm \varphi$ durumları $\mathcal{H}_{ac}(H)$'dedir. @sec:scat-opening kısmının sorusu, böyle her durumun bu türden olup olmadığıdır.

::: definition def:scat-complete (Asimptotik tamlık)
$H_0$'ın spektrumu saf mutlak sürekli olsun ve $\Omega_\pm$ var olsun. $\operatorname{ran} \Omega_+ = \operatorname{ran} \Omega_- = \mathcal{H}_{ac}(H)$ ise bunlara tam denir. Bu özelliğe **asimptotik tamlık** (asymptotic completeness) denir.
:::

Varlık, serbest hareket hakkında bir iddiadır ve Cook yöntemi yalnızca $e^{-itH_0}$'ın kestirimlerini gerektirir. Tamlık ise $H$'nin her durumu hakkında bir iddiadır ve çok daha zordur. Onu üç teorem verir; bunları ispatsız ifade ediyoruz.

::: theorem thm:scat-kato-rosenblum (Kato ve Rosenblum)
$H_0$'ın spektrumu saf mutlak sürekli olsun ve $H - H_0$ sınırlı ve iz sınıfından olsun (@def:cst-trace-class). O zaman $\Omega_\pm(H, H_0)$ vardır ve tamdır.
:::

İspat, $H$ ile $H_0$'ı rezolventleri yoluyla karşılaştırır ve iz sınıfının $\mathcal{H}_{ac}$'yi koruyacak kadar küçük olmasını kullanır. Teorem genel biçiminde, $A - B$ iz sınıfından olduğunda $\operatorname*{s-lim}_{t \to \pm \infty} e^{itA} e^{-itB} P_{ac}(B)$'nin her zaman var olduğunu söyler [@kato1957; @rosenblum1957]. Varsayım simetriktir, dolayısıyla bu, $(H_0, H)$ çifti için de geçerlidir ve @exr:scat-chain-rule alıştırmasındaki zincir kuralı onu tamlığa çevirir. Teorem $-\Delta + V$'ye uygulanmaz, çünkü bir çarpma operatörü $0$ olmadıkça hiçbir zaman kompakt değildir.

::: theorem thm:scat-agmon-kato-kuroda (Agmon, Kato ve Kuroda)
$V$ gerçek olsun ve $\mathbb{R}^n$ üzerinde $\beta > 1$ ile $|V(x)| \le C (1 + |x|)^{-\beta}$ olsun. O zaman $\Omega_\pm(-\Delta + V, -\Delta)$ vardır ve tamdır ve $-\Delta + V$'nin tekil sürekli spektrumu yoktur.
:::

İspat, pozitif eksenin yakınında ağırlıklı uzaylar üzerinde $R_H(\lambda \pm i0)$ rezolventini inceler [@agmon1975; @reedsimon1979]. Enss bunun yerine tamlığın zaman içinde ilerleyen bir ispatını verdi [@enss1978]. $\mathcal{H}_c(H)$'nin bir durumunu faz uzayında bir giden ve bir gelen parçaya ayırır. Giden parça üzerinde $V$ küçüktür ve serbest hareket gerçek harekete yakındır, gelen parçanın ise serbest bir geçmişi vardır. Durumun çok uzakta olduğu zamanları RAGE teoremi (@thm:ston-rage) sağlar.

RAGE ile tamlığın yalın bir anlamı vardır. $\Omega_\pm$'nin tam ve $\mathcal{H}_{sc}(H) = 0$ olduğunu varsayalım. @thm:spbd-spectral-subspaces gereğince şu geçerlidir:
$$ \mathcal{H} = \mathcal{H}_{pp}(H) \oplus \operatorname{ran} \Omega_+ = \mathcal{H}_{pp}(H) \oplus \operatorname{ran} \Omega_- . $$
Demek ki her durum $\psi = \psi_b + \Omega_+ \varphi_+$'dır; burada $\psi_b$, hareketi küçük hatalar farkıyla sınırlı bölgelerde kalan bağlı durumların bir toplamıdır ve şu geçerlidir:
$$ \lVert e^{-itH} \psi - e^{-itH} \psi_b - e^{-itH_0} \varphi_+ \rVert \to 0 \qquad (t \to \infty) . $$
Her durum, bir bağlı durum artı bir saçılma durumudur ve başka hiçbir şey olamaz. @ex:ston-sech-well örneğindeki $-2 \operatorname{sech}^2 x$ kuyusu için bu, bu bölümden alınan olgudur. @thm:scat-agmon-kato-kuroda gereğince $\mathcal{H}_c = \mathcal{H}_{ac} = \operatorname{ran} \Omega_\pm$'dir ve $-1$ biricik özdeğer ve basit olduğundan (@prop:scat-sech-bound-state) $\mathcal{H}_{pp}$, $\operatorname{sech} x$ ile gerilir.

::: check chk:scat-completeness
1. $\Omega_\pm$ tam olsun ve $H$'nin özdeğeri ve tekil sürekli spektrumu olmasın. $\Omega_\pm$ üniter midir?
2. Kato-Rosenblum teoremi neden $-\Delta + V$'ye uygulanamaz?
:::
