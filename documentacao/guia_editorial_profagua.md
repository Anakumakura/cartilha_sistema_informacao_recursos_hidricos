# Caderno Editorial e Metodológico: Cartilha Técnica PROFÁGUA / UNEMAT
**Recursos Hídricos e Hidrometeorologia no Brasil e em Mato Grosso**  
*Guia Prático dos Sistemas Oficiais: SNIRH/HidroWeb (ANA), Geoportal SEMA-MT, INMET e CEMADEN*

---

## 1. Catalogação dos Prints Reais Integrados à Cartilha

Foram integradas as capturas de tela reais dos sistemas públicos oficiais, organizadas em 4 eixos temáticos:

| Eixo / Sistema | Imagens Oficiais Utilizadas | O que a Tela Mostra / Aplicação Didática |
| :--- | :--- | :--- |
| **SNIRH / HidroWeb (ANA)** | `print_hidroweb_busca_mt.jpg`<br>`print_hidroweb_mapa.jpg`<br>`print_hidroweb_downloads.png`<br>`print_hidroweb_api.png` | • **Busca MT:** Toda a densa malha de drenagem azul do Brasil com o filtro no Estado de MT.<br>• **Mapa da RHN:** Janelas abertas com ferramentas de medição (1.136 km), tabela com código e nome dos postos de MT e galeria de mapas base.<br>• **Downloads & API:** Instalador do Hidro, banco `.mdb` vazio, inventário nacional de estações e formulário de solicitação de API para scripts em Python/R. |
| **Geoportal SEMA-MT** | `print_sema_base_referencia.jpg`<br>`print_sema_hidrografia_1_25000.jpg`<br>`print_sema_outorgas_siga.jpg` | • **Base de Referência:** Árvore de camadas com cursos d'água, drenos, massas d'água, limites e terras indígenas.<br>• **Hidrografia 1:25.000:** Traçado vetorial azul em altíssima resolução cobrindo as 3 bacias de MT (Amazônica, Paraguai e Tocantins-Araguaia), com datum SIRGAS 2000 (EPSG:4674).<br>• **SIGA Hídrico / Outorgas:** Milhares de pontos de captação superficial, subterrânea (poços), diluição de efluentes e barramentos georreferenciados. |
| **INMET (Clima)** | `print_inmet_mapa_satelite.jpg`<br>`print_inmet_painel_estacoes.jpg`<br>`print_inmet_estacao_nova_maringa.png` | • **Mapa & Satélite:** Estações automáticas (verde), convencionais (azul) e pluviômetros automáticos (roxo) sobrepostos à imagem do satélite GOES.<br>• **Estação Nova Maringá - MT:** Gráfico interativo com seleção de parâmetros (chuva horária, diária, mensal, temperatura e umidade) e botão de exportação em `.CSV`. |
| **CEMADEN (Risco)** | `print_cemaden_mapa_pcd.jpg`<br>`print_cemaden_download_pcd.jpg`<br>`print_cemaden_municipios.png` | • **PCDs & Chuva 24h:** Classificação por cores (<10 mm, 10-30 mm, 30-70 mm e >70 mm de chuva acumulada em 24h).<br>• **Download de Dados:** Radares meteorológicos, estações pluviométricas, hidrológicas, acqua e geotécnicas para prevenção de desastres (cheias e secas). |

---

## 2. Acesso à Nova Versão Digital Completa (Link Oficial Permanente)

A cartilha interativa oficial está publicada permanentemente em:
* 🌐 **Link Público Oficial (GitHub Pages):** **[https://anakumakura.github.io/cartilha_sistema_informacao_recursos_hidricos/](https://anakumakura.github.io/cartilha_sistema_informacao_recursos_hidricos/)**
* 📁 **Versão Local Offline:** **[cartilha_profagua_recursos_hidricos.html](file:///C:/MESTRADO_PROFAGUA_2026/INSTRUMENTOS_PARA_GEST%C3%83O_DE_RECURSOS_HIDRICOS_SOLANGE_ARROLHO/PRODUTO/cartilha_profagua_recursos_hidricos.html)**

### Recursos da Nova Versão:
1. **Design de Publicação Científica:** Layout clean com tipografia *Plus Jakarta Sans* e paleta temática de recursos hídricos.
2. **Prints Reais Integrados em Molduras de Navegador:** Cada tela conta com indicação de URL, título do sistema e legendas técnicas.
3. **Pins Numerados de Chamada (❶, ❷, ❸, ❹):** Conectam visualmente o elemento da imagem à explicação do texto.
4. **Matriz Decisória Integrada:** Tabela comparando lado a lado as funcionalidades e indicações da ANA, SEMA-MT, INMET e CEMADEN.
5. **Botão de Exportação para PDF / Impressão:** Configurado com CSS `@media print` e quebras de página automáticas (`page-break: always`).

---

## 3. Roteiro Sugerido de Apresentação perante a Banca

Para a avaliação na disciplina **Instrumentos para a Gestão de Recursos Hídricos** (Docente: **Prof.ª Dr.ª Solange Aparecida Arrolho da Silva**):

* **Momento 1 (Introdução - 3 min):** Justificar a relevância pedagógica do Guia. Destacar que Mato Grosso é a "caixa d'água" do Centro-Oeste e que o domínio sobre rios federais vs. rios estaduais exige consulta a sistemas distintos.
* **Momento 2 (Nível Federal - 4 min):** Apresentar as telas do **HidroWeb**, destacando a busca por Mato Grosso e como pesquisadores podem usar tanto a interface visual quanto os downloads de inventários e acesso automatizado por API.
* **Momento 3 (Nível Estadual - 4 min):** Apresentar o **Geoportal SEMA-MT**, exibindo a malha detalhada de 1:25.000 e como a sobreposição de outorgas (SIGA Hídrico) com o SIMCAR viabiliza o controle social e a fiscalização de bacias críticas.
* **Momento 4 (Hidrometeorologia e Riscos - 3 min):** Mostrar a inovação de incluir o **INMET** (com a estação de Nova Maringá - MT) e o **CEMADEN** (alertas e chuvas em 24h), conectando a hidrologia clássica à previsão climática e prevenção de desastres.
* **Momento 5 (Conclusão - 1 min):** Apresentar a **Matriz Decisória** como síntese didática para orientar alunos do Ensino Médio e do Ensino Superior.

---

## 4. Declaração de Uso de Inteligência Artificial e Referência ABNT

Conforme os princípios de integridade acadêmica preconizados pela CAPES, CNPq e COPE, inclui-se a formalização do uso de ferramentas de IA Generativa:

### Citação ABNT NBR 6023 (Slide 14):
> GOOGLE. **Antigravity / Gemini**: modelo de inteligência artificial generativa aplicado como suporte computacional para diagramação, design instrucional e tratamento visual. Versão 3.8. Mountain View: Google DeepMind, 2026.

### Nota de Transparência Científica:
> *"O recurso de Inteligência Artificial Generativa (IA) foi utilizado exclusivamente como ferramenta de apoio computacional para estruturação pedagógica, programação visual e formatação editorial. A curadoria, validação técnica e autoria dos conteúdos cabem inteiramente aos discentes e à docente responsável."*
