---
title: Genel olarak ultrafiltreler
source: content/F2-logic/02-boolean-algebras-sat/06-bool-zorn.md
source_hash: "fd3a7fa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Zorn lemması ile ultrafiltre lemması {#sec:bool-zorn-link link=A2}

Bu kısım, bölümü A2'deki [[zorns-lemma|Zorn lemması]] ile (@thm:fld-zorn) bağlar. Kitabın geri kalanı, Bölüm 8'deki tek bir kullanım dışında, bu kısma bağlı değildir. Kısım, @lem:bool-ultrafilter-exists lemmasındaki “sayılabilir” koşulunu ve böylece Stone teoremindeki aynı koşulu kaldırır.

::: theorem thm:bool-ultrafilter-lemma (Ultrafiltre lemması)
$B$ bir Boole cebiri olsun. $B$'nin her $F$ öz filtresi bir ultrafiltrenin içinde yer alır.
:::

::: proof
$P$, $F$'yi içeren öz filtrelerin kümesi olsun ve $\subseteq$ ile sıralansın. $F \in P$ olduğundan $P$ boş değildir. $C$, $P$ içinde boş olmayan bir zincir ve $G$ de üyelerinin birleşimi olsun. $G$'nin iki elemanı, $C$'nin $G_1$ ve $G_2$ üyelerinde yer alır ve $C$ bir zincir olduğundan bunlardan biri ötekini içerir. Böylece iki eleman da $C$'nin tek bir öz filtresinde yer alır ve bir filtrenin koşulları $G$ için geçerlidir. Ayrıca $0 \notin G$. Demek ki $G \in P$ ve $G$, $C$ için bir üst sınırdır. Zorn lemması gereğince $P$'nin bir maksimal elemanı $U$ vardır. $U_1 \supseteq U$ olan bir öz filtre $F$'yi de içerir, dolayısıyla $P$ içindedir ve maksimallik gereğince $U_1 = U$ olur. Demek ki $U$ bir ultrafiltredir.
:::

::: lean thm:bool-ultrafilter-lemma
:::

@thm:bool-stone ile her Boole cebiri bir küme cebirine izomorftur. @lem:bool-ultrafilter-exists ispatı bir karar listesi oluşturdu. Zorn lemması bu listenin yerini alır ve $U$'yu bulmak için bir yöntem vermez.

Lemmayı, $\mathcal{P}(I)$ içinde sonsuz bir $I$ kümesinin sonlu tümleyenli alt kümelerinin filtresine uygulayın. Lemma, sonlu tümleyenli her kümeyi içeren bir $U$ ultrafiltresi verir. Hiçbir sonlu küme $U$ içinde yer almaz, çünkü onun tümleyeni yer alır. Bu yüzden $U$, bir $i$ noktasının $\{A : i \in A\}$ esas filtresi değildir: esas olmayan bir ultrafiltredir. İspat, $\mathcal{P}(\mathbb{N})$ içinde böyle bir ultrafiltrenin tarifini vermez, ama bunlar vardır ve Bölüm 8 ultraçarpımları bunlarla kurar.
