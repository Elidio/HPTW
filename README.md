# Generates a due-diligence dashboard .tex from a config dict.
PREAMBLE = r'''\documentclass[10pt,a4paper]{article}
\usepackage{fontspec}
\setmainfont{TeX Gyre Termes}[Ligatures=TeX]
\newfontfamily\headingfont{TeX Gyre Heros}
\usepackage[a4paper,top=1.3cm,bottom=1.3cm,left=1.5cm,right=1.5cm]{geometry}
\usepackage[dvipsnames]{xcolor}
\usepackage{titlesec}
\usepackage{tikz}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}
\usetikzlibrary{shapes.geometric,calc}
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
\titlespacing{\section}{0pt}{9pt}{4pt}
\titleformat{\section}{\headingfont\bfseries\large\color{accent}}{}{0em}{}[{\color{rule}\titlerule[0.8pt]}]
\newcommand{\gauge}[4]{%
  \begin{tikzpicture}
    \node[anchor=west, text width=4.2cm, align=left, font=\headingfont\small\bfseries] at (0,0) {#1};
    \fill[track, rounded corners=2pt] (4.4,-0.16) rectangle (12.4,0.16);
    \fill[#3, rounded corners=2pt] (4.4,-0.16) rectangle ({4.4+0.08*#2},0.16);
    \node[anchor=west, font=\headingfont\small\bfseries, text=#3] at (12.55,0) {#2};
    \node[anchor=west, text width=4.2cm, align=left, font=\scriptsize\itshape, text=muted] at (13.3,0) {#4};
  \end{tikzpicture}\\[3.5pt]
}
\newcommand{\donut}[3]{%
  \begin{tikzpicture}[scale=1]
    \def\R{1.05}\def\r{0.62}
    \fill[track] (0,0) circle (\R);\fill[white] (0,0) circle (\r);
    \pgfmathsetmacro\ang{3.6*#1}
    \fill[#2] (0,0) -- (90:\R) arc (90:{90-\ang}:\R) -- cycle;
    \fill[white] (0,0) circle (\r);
    \node[font=\headingfont\Large\bfseries, text=#2] at (0,0.08) {#1};
    \node[font=\scriptsize, text=muted] at (0,-0.32) {/ 100};
    \node[font=\headingfont\footnotesize\bfseries, align=center, text width=3cm] at (0,-1.45) {#3};
  \end{tikzpicture}%
}
\begin{document}
'''

def build(cfg):
    s = PREAMBLE
    s += r'{\headingfont\bfseries\huge ' + cfg['company'] + r' --- Selo HPTW}\\[1pt]' + '\n'
    s += r'{\headingfont\small\color{muted} Painel de due diligence do empregador \textbullet\ gerado de fontes públicas}\\[3pt]' + '\n'
    s += r'{\headingfont\large\color{accent} ' + cfg['role'] + r'}\\[3pt]' + '\n'
    # hiring-type tag (always, when provided)
    if cfg.get('hiring'):
        s += r'{\headingfont\small\bfseries\color{muted} Tipo de contratação: ' + cfg['hiring'] + r'}\\[4pt]' + '\n'
    s += r'{\color{muted}\small' + '\n' + cfg['subtitle'] + '\n}\n'
    s += r'\vspace{4pt}' + '\n' + r'{\color{rule}\hrule height 1pt}' + '\n' + r'\vspace{6pt}' + '\n\n'
    # confidence banner (only for client hypotheses)
    if cfg.get('conf_banner'):
        s += r'\begin{center}\headingfont\bfseries\color{' + cfg.get('conf_color','accent') + r'}' + '\n'
        s += cfg['conf_banner'] + '\n' + r'\end{center}' + '\n' + r'\vspace{4pt}' + '\n\n'
    # donuts
    s += r'\section{Visão Geral}' + '\n' + r'\vspace{6pt}' + '\n' + r'\begin{center}' + '\n'
    donuts = []
    for v,c,l in cfg['donuts']:
        donuts.append(r'\donut{%d}{%s}{%s}' % (v,c,l))
    s += (r'\hspace{0.6cm}'+'\n').join(donuts) + '\n' + r'\end{center}' + '\n' + r'\vspace{4pt}' + '\n\n'
    # salary range band (always shown) — compact single line
    s += r'\begin{center}' + '\n'
    s += r'\fcolorbox{rule}{white}{\parbox{0.94\linewidth}{\centering\vspace{1pt}' + '\n'
    s += r'{\headingfont\bfseries\color{accent} Faixa salarial estimada:}\ ' + '\n'
    s += r'{\headingfont\bfseries ' + cfg['salary_range'] + r'}\ \ ' + '\n'
    s += r'{\scriptsize\color{muted}\itshape ' + cfg['salary_note'] + r'}\vspace{1pt}}}' + '\n'
    s += r'\end{center}' + '\n' + r'\vspace{4pt}' + '\n\n'
    # gauges
    s += r'\section{Índices Detalhados}' + '\n' + r'\vspace{5pt}' + '\n\n'
    for label,v,c,note in cfg['gauges']:
        s += r'\gauge{%s}{%d}{%s}{%s}' % (label,v,c,note) + '\n'
    s += '\n' + r'\vspace{3pt}' + '\n\n'
    # notes
    s += r'\section{Leitura dos Índices}' + '\n' + r'\vspace{3pt}' + '\n' + r'{\small' + '\n'
    if cfg.get('hypothesis'):
        s += r'\textbf{\color{accent}Hipótese de cliente.} ' + cfg['hypothesis'] + r' \\[3pt]' + '\n\n'
    if cfg.get('signals'):
        s += cfg['signals'] + r' \\[3pt]' + '\n\n'
    s += r'\textbf{\color{good}Pontos fortes.} ' + cfg['strengths'] + '\n\n' + r'\vspace{4pt}' + '\n'
    s += r'\textbf{\color{mid}Atenção.} ' + cfg['attention'] + '\n\n' + r'\vspace{4pt}' + '\n'
    s += r'\textbf{\color{low}Riscos.} ' + cfg['risks'] + '\n\n' + r'\vspace{6pt}' + '\n'
    s += r'\textbf{O que perguntar na entrevista} (mira nos pontos fracos): ' + cfg['questions'] + '.\n}\n'
    # footer
    s += r'\vspace{8pt}' + '\n' + r'{\color{rule}\hrule height 0.5pt}' + '\n' + r'\vspace{3pt}' + '\n'
    s += r'{\scriptsize\color{muted}\itshape' + '\n'
    if cfg.get('conf_word'):
        s += (r'Cliente final NÃO confirmado --- este painel assume ' + cfg['company'] + r' como hipótese '
              + '(' + cfg['conf_word'] + r' confiança) a partir da carteira de clientes da intermediária. '
              r'Índices são leitura subjetiva de fontes públicas auto-selecionadas; asterisco (*) = estimado. '
              r'Confirme o cliente com o recrutador antes de tirar conclusões.' + '\n}\n')
    else:
        s += (r'Índices são leitura subjetiva de fontes públicas auto-selecionadas, não medida objetiva; '
              r'asterisco (*) = estimado. Leituras de texto da vaga e perguntas de filtro são inferência, '
              r'não fato. Servem como referência rápida, não como veredito.' + '\n}\n')
    s += r'\end{document}' + '\n'
    return s

import json, sys
path = sys.argv[1] if len(sys.argv) > 1 else '/home/claude/dash_configs.json'
cfgs = json.load(open(path))
for name, cfg in cfgs.items():
    open('/home/claude/dd_%s.tex' % name, 'w').write(build(cfg))
    print('wrote dd_%s.tex' % name)
