---
title: Alıştırmalar
source: content/F5-computability/06-halting-problem/exercises.md
source_hash: "2aeb1a60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:halt-index-short {level=1}
$\mathrm{dec}(1, 3), \mathrm{inc}(0)$ programının numarasını ve hesapladığı tek argümanlı fonksiyonu bulun. Sonra $P_{100}$ programını ve fonksiyonunu bulun.
:::

::: exercise exr:halt-first-partial {level=1}
@fig:halt-numbering içindeki numaralandırmayı kullanarak her $e < 20$ için $\varphi_e$ fonksiyonunun tam olduğunu gösterin. $W_e \ne \mathbb{N}$ olan en küçük $e$ hangisidir?
:::

::: exercise exr:halt-universal-loop {level=2}
@alg:halt-universal yorumlayıcısını $P_{22} = \mathrm{dec}(0, 1)$ programı ve $0$ girdisi üzerinde izleyin. İzin ilk üç satırını $(\ell, c, G)$ olarak yazın ve programın neden hiç durmadığını söyleyin.
:::

::: exercise exr:halt-zero-input {level=2}
$\{ e : \varphi_e(0) \downarrow \}$ kümesinin karar verilebilir olmadığını ispatlayın. s-m-n teoremini kullanarak $e$ sayısından, girdisini yok sayan ve $P_e$ programını $e$ üzerinde çalıştıran bir program kurun.
:::

::: exercise exr:halt-total-set {level=2}
@sec:halt-smn içindeki $g(a) = s^1_1(e, a)$ fonksiyonunu kullanarak $\{ e : \varphi_e \text{ tam} \}$ kümesinin karar verilebilir olmadığını ispatlayın.
:::

::: exercise exr:halt-k-range {level=2}
$K$ kümesinin tam bir hesaplanabilir fonksiyonun görüntü kümesi olduğunu gösterin. @alg:halt-dovetail algoritmasını ve $K$ kümesinin sonsuz olduğunu kullanın.
:::

::: exercise exr:halt-s-blank {level=3}
1. $S$ hesaplanabilir olsaydı, @def:turm-busy-beaver tanımındaki biçimde bir Turing makinesinin boş şeritte durup durmadığına karar verilebilir olacağını gösterin.
2. Bu problemin karar verilebilir olmadığını gösterin: @thm:turm-equivalence ve @thm:halt-smn kullanarak $e$ sayısından, boş şeritte ancak ve ancak $P_e$ programı $e$ üzerinde duruyorsa duran bir Turing makinesi kurun.
:::

::: exercise exr:halt-two-values {level=3}
$\varphi_e(e) = 0$ ise $\psi(e) = 1$ olsun. $\varphi_e(e)$ tanımlı ve $0$ değilse $\psi(e) = 0$ olsun. Diğer durumlarda $\psi(e)$ tanımsız olsun. $\psi$ fonksiyonunun kısmi hesaplanabilir olduğunu ve tam hesaplanabilir hiçbir genişlemesinin bulunmadığını ispatlayın. Demek ki değerleri $\{ 0, 1 \}$ kümesinde olan bir fonksiyonun bile hiç genişlemesi olmayabilir.
:::

::: exercise exr:halt-smn-length {level=3}
Sabit $e$, $m$ ve $n$ için $s^m_n(e, a)$ ifadesinin $a$ bakımından birebir olduğunu ve $s^m_n(e, a) > e$ olduğunu gösterin. Buradan her hesaplanabilir fonksiyonun sonsuz sayıda indisi olduğu sonucunu yeniden çıkarın.
:::

::: exercise exr:halt-turing1937 {level=4 source=turing1937}
Turing'in makalesinin 8. kısmı, hiçbir makinenin bir makinenin *dairesiz* olup olmadığına, yani sonsuz sayıda basamak yazdırıp yazdırmadığına karar veremeyeceğini ispatlar. Argümanı okuyun. Bu argümanın neden duran makineleri değil de dairesiz makineleri kullandığını ve oradaki köşegen makinenin @thm:halt-halting teoremindeki $D$ ile nasıl karşılık geldiğini açıklayın.
:::

::: exercise exr:halt-rado1962 {level=4 source=rado1962}
Radó'nun makalesi $\Sigma$ fonksiyonunun hesaplanabilir olmadığını ispatlar. Bu daha zayıf olgunun kısa bir ispatını verin. $\Sigma$ fonksiyonunun hesaplanabilir olduğunu varsayın, $x \mapsto \Sigma(2x) + 1$ fonksiyonunu hesaplayan $C$ durumlu bir makine alın, önüne @thm:halt-busy-beaver teoremindeki $\mathrm{Wr}_x$ makinesini koyun ve $x$ sayısını uygun seçin.
:::

::: exercise exr:halt-compute {level=2 compute=true}
`examples/F5/univ` Go paketini, `examples` dizininden `go test ./F5/univ` ile ya da kendi programınızı kullanın.

1. Bölüm 1'deki Mult programının numarası üzerinde $x, y \le 3$ için `Universal` fonksiyonunu çalıştırın. Çıktıları ve tur sayılarını doğrudan bir çalıştırmanın adımlarıyla karşılaştırın.
2. $P_{56}$ üzerinde `Dovetail` fonksiyonunu $20$ aşama için çalıştırın. Hangi girdiler, hangi aşamalarda listelenir?
3. `Smn` ile $s^1_1(e_{\mathrm{Mult}}, 3)$ programını kurun ve $y \le 10$ için $3y$ değerini hesapladığını kontrol edin.
:::

::: exercise exr:halt-lean {level=2 lean=true}
Lean'de Mathlib ile `ComputablePred.halting_problem` sonucundan `¬ComputablePred fun c => (Nat.Partrec.Code.eval c 0).Dom` önermesini ispatlayın. Sonra `ComputablePred.halting_problem_re` ve `Nat.Partrec.Code.eval_part` ifadelerini okuyun ve bu bölümün hangi sonuçlarına karşılık geldiklerini söyleyin.
:::

::: lean exr:halt-lean
:::
