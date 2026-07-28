% =====================================================================
% Company Due-Diligence Dashboard --- generic LaTeX template
% Compile with XeLaTeX. Replace every <PLACEHOLDER> and each index value.
% Colors: good (green) high, mid (amber) medium, low (red) low.
% An asterisk (*) after a note marks an ESTIMATED index (no hard data found).
% =====================================================================
\documentclass[10pt,a4paper]{article}

% ---------- Fonts & encoding (XeLaTeX) ----------
\usepackage{fontspec}
\setmainfont{TeX Gyre Termes}[Ligatures=TeX]
\newfontfamily\headingfont{TeX Gyre Heros}

% ---------- Layout ----------
\usepackage[a4paper,top=1.3cm,bottom=1.3cm,left=1.5cm,right=1.5cm]{geometry}
\usepackage[dvipsnames]{xcolor}
\usepackage{titlesec}
\usepackage{tikz}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}
\usetikzlibrary{shapes.geometric,calc}

% ---------- Colors ----------
\definecolor{ink}{HTML}{1A1A1A}
\definecolor{accent}{HTML}{0B3D5C}
\definecolor{rule}{HTML}{C7CDD1}
\definecolor{muted}{HTML}{55606A}
\definecolor{track}{HTML}{E4E8EA}
\definecolor{good}{HTML}{2E7D57}
\definecolor{mid}{HTML}{C9922B}
\definecolor{low}{HTML}{B14A3B}

\color{ink}
\setlength{\parindent}{0pt}

% ---------- Section formatting ----------
\titlespacing{\section}{0pt}{9pt}{4pt}
\titleformat{\section}
  {\headingfont\bfseries\large\color{accent}}
  {}{0em}{}[{\color{rule}\titlerule[0.8pt]}]

% ---------- Horizontal gauge bar ----------
% \gauge{label}{value 0-100}{color}{short note}
\newcommand{\gauge}[4]{%
  \begin{tikzpicture}
    \node[anchor=west, text width=4.2cm, align=left, font=\headingfont\small\bfseries]
      at (0,0) {#1};
    \fill[track, rounded corners=2pt] (4.4,-0.16) rectangle (12.4,0.16);
    \fill[#3, rounded corners=2pt] (4.4,-0.16) rectangle ({4.4+0.08*#2},0.16);
    \node[anchor=west, font=\headingfont\small\bfseries, text=#3] at (12.55,0) {#2};
    \node[anchor=west, text width=4.2cm, align=left, font=\scriptsize\itshape, text=muted]
      at (13.3,0) {#4};
  \end{tikzpicture}\\[5pt]
}

% ---------- Donut / disk chart ----------
% \donut{value 0-100}{color}{center label}
\newcommand{\donut}[3]{%
  \begin{tikzpicture}[scale=1]
    \def\R{1.05}\def\r{0.62}
    \fill[track] (0,0) circle (\R);
    \fill[white] (0,0) circle (\r);
    \pgfmathsetmacro\ang{3.6*#1}
    \fill[#2] (0,0) -- (90:\R) arc (90:{90-\ang}:\R) -- cycle;
    \fill[white] (0,0) circle (\r);
    \node[font=\headingfont\Large\bfseries, text=#2] at (0,0.08) {#1};
    \node[font=\scriptsize, text=muted] at (0,-0.32) {/ 100};
    \node[font=\headingfont\footnotesize\bfseries, align=center, text width=3cm]
      at (0,-1.45) {#3};
  \end{tikzpicture}%
}

\begin{document}

% ======================= HEADER =======================
{\headingfont\bfseries\huge <COMPANY> --- Painel de Due Diligence}\\[2pt]
{\headingfont\large\color{accent} <ROLE> \textbar\ <LOCATION>}\\[3pt]
% Hiring-type tag: "Contrata para si" or "Intermediária (aloca em cliente: <name/hypothesis>)"
{\headingfont\small\bfseries\color{muted} Tipo de contratação: <Contrata para si | Intermediária --- aloca em cliente>}\\[4pt]
{\color{muted}\small
Leitura rápida para decisão. Índices de 0 a 100, onde \textbf{maior = melhor para o candidato}.
Base: avaliações públicas, dados de mercado, registros trabalhistas e resultados financeiros.
Um asterisco (*) marca índice \textbf{estimado} por falta de dado direto.
}
\vspace{5pt}
{\color{rule}\hrule height 1pt}
\vspace{8pt}

% OPTIONAL — confidence banner. Include ONLY when this dashboard is a client hypothesis
% (intermediary case, employer inferred). One per candidate when several tie, ranked most
% likely first. Delete this block for a direct-hire / named-employer dashboard.
% Color: good (high), mid (medium), low (low).
\begin{center}\headingfont\bfseries\color{<good|mid|low>}
Cliente provável \#<N> --- confiança <ALTA|MÉDIA|BAIXA> (<one-line evidence>)
\end{center}
\vspace{4pt}

% ======================= DISK SUMMARY =======================
% Four headline indices. Pick the four most decision-relevant.
\section{Visão Geral}
\vspace{6pt}
\begin{center}
\donut{<V1>}{<C1>}{<LABEL 1>}\hspace{0.6cm}
\donut{<V2>}{<C2>}{<LABEL 2>}\hspace{0.6cm}
\donut{<V3>}{<C3>}{<LABEL 3>}\hspace{0.6cm}
\donut{<V4>}{<C4>}{<LABEL 4>}
\end{center}
\vspace{6pt}

% ---- SALARY RANGE BAND (always show) ----
% Explicit numeric range, not just the 0-100 index. Use the contract model that
% applies (PJ mensal, CLT mensal, annual — whatever the market/role uses).
\begin{center}
\fcolorbox{rule}{white}{\parbox{0.94\linewidth}{\centering\vspace{1pt}
{\headingfont\bfseries\color{accent} Faixa salarial estimada:}\ 
{\headingfont\bfseries <RANGE, e.g. PJ R\$ 15.000 -- 22.000/mês>}\ \ 
{\scriptsize\color{muted}\itshape <one-line basis for the estimate>}\vspace{1pt}}}
\end{center}
\vspace{8pt}

% ======================= INDEX BARS =======================
% Full index set. Keep 8-12. Color each good/mid/low by the score.
% Add * to the note for any ESTIMATED index.
\section{Índices Detalhados}
\vspace{8pt}

\gauge{Remuneração}{<V>}{<C>}{<nota curta>}
\gauge{Benefícios}{<V>}{<C>}{<nota curta>}
\gauge{Trabalho remoto}{<V>}{<C>}{<nota curta>}
\gauge{Turnover}{<V>}{<C>}{<nota curta>}
\gauge{Salubridade}{<V>}{<C>}{<nota curta (inclui dado setorial CNAE*)>}
\gauge{Equilíbrio vida-trabalho}{<V>}{<C>}{<nota curta>}
\gauge{Qualidade da liderança}{<V>}{<C>}{<nota curta>}
\gauge{Oportunidades internas}{<V>}{<C>}{<nota curta>}
\gauge{Burocracia}{<V>}{<C>}{<nota curta>}
\gauge{Litigância}{<V>}{<C>}{<nota curta>}
\gauge{Estabilidade}{<V>}{<C>}{<nota curta>}

\vspace{6pt}

% ======================= NOTES =======================
\section{Leitura dos Índices}
\vspace{3pt}
{\small
% OPTIONAL — only when the employer was inferred, not named. Delete this block if the
% employer is known. State candidates with confidence; never a bare name as fact.
\textbf{\color{accent}Provável empregador (estimativa).}
<top 1-3 candidates, each with confidence high/medium/low and the evidence>. \\[3pt]

% ALWAYS include when a posting was analyzed — what the offer text and screening
% questions leak (stack, seniority, work model, what the company values or fears,
% conspicuous omissions). Frame as inference: "a vaga sugere / o filtro entrega".
\textbf{\color{accent}O que a vaga vaza.} <offer-text subtext + screening-question reads>. \\[3pt]

\textbf{\color{good}Pontos fortes.} <two or three sentences on the strengths>

\vspace{4pt}
\textbf{\color{mid}Atenção.} <two or three sentences on the mixed signals>

\vspace{4pt}
\textbf{\color{low}Riscos.} <two or three sentences on the weaknesses>

\vspace{6pt}
\textbf{O que perguntar na entrevista} (mira nos pontos fracos):
<three targeted questions>.
}

\vspace{8pt}
{\color{rule}\hrule height 0.5pt}
\vspace{3pt}
{\scriptsize\color{muted}\itshape
Índices são leitura subjetiva de fontes públicas auto-selecionadas, não medida objetiva.
Índices com asterisco (*) são estimados por falta de dado direto.
Leituras do texto da vaga e das perguntas de filtro são inferência, não fato.
Servem como referência rápida, não como veredito.
}

\end{document}
