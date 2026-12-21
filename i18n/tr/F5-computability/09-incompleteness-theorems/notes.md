---
title: Notlar
source: content/F5-computability/09-incompleteness-theorems/notes.md
source_hash: "05838161"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gödel, 1931'de birinci teoremi $\omega$-tutarlı teoriler için ispatladı. Bunu $\beta$ fonksiyonuyla ve kendi ispatlanabilirliğini reddeden cümleyle yaptı, ikinci teoremi de duyurdu [@godel1931]. Rosser, 1936'da $\omega$-tutarlılığın yerine tutarlılığı koydu [@rosser1936]. Hilbert ve Bernays, 1939'da ikinci teoremin ilk tam ispatını verdi [@hilbertbernays1939]. Löb, Henkin'in sorusunu yanıtlamak için 1955'te onların koşullarını sadeleştirdi [@lob1955]. Kleene, eksiklik sonucunu hesaplanabilir fonksiyonlar teorisinden ve özyinelemeli ayrılamaz kümelerden türetti [@kleene1952]. Tarski, Mostowski ve Robinson, 1953'te özünde karar verilemezliği, sonlu $\mathsf{Q}$ teorisini ve yorum yöntemini ortaya koydu [@tarski1953]. Julia Robinson, 1949'da $\mathbb{Z}$ kümesini $\mathbb{Q}$ cisminde tanımladı [@robinson1949]. Tarski ise gerçek sayılar cismi için karar yöntemi verdi [@tarski1951]. Tennenbaum, teoremini 1959'da bir özette duyurdu [@tennenbaum1959].

## Buradan nereye

Bölüm 10, sınırlı bir formülün önündeki niceleyicileri sayar ve aritmetik hiyerarşiyi bu bölümdeki $\Sigma_1$ kümeleri üzerine kurar. Bölüm 12, Chaitin'in eksiklik teoremini ispatlar. Bu teorem eksikliği durma probleminden değil, bilgiden çıkarır. Bölüm 13, @thm:ginc-ce-sigma-one sonucunu güçlendirir: her h.s. küme, hiç sınırlı niceleyici içermeyen bir polinom denklemiyle tanımlanır. F13, $\mathsf{PA}$'nın tutarlılığını bir ordinal boyunca tümevarımla ispatlar. İkinci teorem, bu ispatın $\mathsf{PA}$'nın dışında kalmasını zorunlu kılar.

## Başka kitaplar

[@smith2013], eksiklik teoremlerini iki yolla ispatlar: köşegen lemmasıyla ve hesaplanabilirlikle. Türetilebilirlik koşullarını da ayrıntılı biçimde ispatlar. [@kaye1991], $\mathsf{PA}$ modellerini ele alır ve çarpma için Tennenbaum teoremini içerir. [@mathlib2026]'da $\beta$ fonksiyonu `Nat.beta` olarak, yanında `Nat.unbeta` ve `Nat.beta_unbeta_coe` ile bulunur.
