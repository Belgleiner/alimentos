​Autoria e Créditos

Projeto desenvolvido por **Belizza Araújo**.

Se você utilizar, adaptar, redistribuir ou se basear neste código (total ou parcialmente), **é obrigatório manter e dar os devidos créditos à autora original** e indicar o repositório de origem:

- **Autora:** Belizza Araújo
- **Repositório original:** https://github.com/belgleiner/nome-do-repositorio

🌸 Suíte de Ferramentas Jurídicas Digitais – Belizza Araújo

​Série de aplicações web progressivas (PWAs) desenvolvidas para facilitar o acesso à informação jurídica e apoiar o atendimento ao cidadão com Linguagem Simples, Acessibilidade e Precisão Técnica.

​📊 1. Calculadora de Pensão Alimentícia (belgleiner.github.io/alimentos)

​Simulador voltado à estimativa da obrigação alimentar com clareza sobre a base de incidência e os descontos legais.

• ​Dualidade de base: Cálculo sobre o Salário Mínimo Vigente (com atualização via API do Banco Central e fallback offline/salvo) ou sobre Rendimentos Brutos (com opção de incluir 13º salário e 1/3 de férias).
​Descontos legais (INSS e IRPF – referência 2026):
​Modo Automático: Aplica as faixas progressivas e regras vigentes de referência para projeções rápidas.
​Modo Manual: Permite informar exatamente os valores de INSS e IRPF descontados em folha — útil para servidores públicos ou regimes próprios.
• ​Resumo pronto para envio: Gera texto formatado para WhatsApp e cópia rápida com o detalhamento da simulação e orientação sobre a Defensoria Pública de Pernambuco (DPE-PE).
• ​Premissa jurídica: Parte do entendimento que exclui contribuições previdenciárias e imposto de renda da base de cálculo quando determinado o desconto sobre rendimentos líquidos, incidindo o percentual sobre o valor líquido apurado.

​📅 2. Calculadora de Prazos Processuais (TJPE) (belgleiner.github.io/calculadorajuridica)

​Ferramenta voltada ao controle de prazos processuais para a prática de atos processuais pelas partes e pelos advogados no âmbito do Tribunal de Justiça de Pernambuco.

• ​Seleção de perfil (Cidadão leigo ou Advogado / Servidor): Adapta a leitura e o nível de detalhamento para quem busca orientação acessível ou para quem atua tecnicamente no processo.
• ​Calendário estadual e suspensões: Considera feriados estaduais de Pernambuco (sem feriados municipais), além de suspensões excepcionais de prazo.
• ​Contagem em dias úteis: Segue a sistemática do CPC/2015, desconsiderando finais de semana e feriados previstos.
• ​Integração com a agenda: Permite enviar o prazo final ou a data da audiência diretamente para a agenda do dispositivo, facilitando lembretes e evitando perdas de data.
• ​Prerrogativas e apoio operacional: Suporta configurações específicas de contagem (como prazos em dobro da LC 80/94) e auxilia no acompanhamento tempestivo dos prazos das partes e de seus procuradores, prevenindo preclusões.

​🛠️ Especificações Técnicas (Core)

• ​Offline-First: Uso de Service Workers para abertura e funcionamento mesmo em locais com sinal instável ou sem internet.
• ​Personalização visual: Temas de interface (Rosé, Azul e Cinza) para adaptar o visual ao contexto de uso.
• ​Privacidade local: Os valores digitados nas simulações são processados no próprio navegador do usuário, sem armazenamento de dados pessoais da simulação em servidor próprio.

​⚖️ Sobre a Idealizadora

​"A tecnologia deve servir como ponte para o acesso à justiça, traduzindo o 'juridiquês' em números e datas compreensíveis para todos."

​Belizza Araújo — Oficiala de Justiça do TJPE, Mestra em Ciências Jurídicas, graduada em Direito e em Fisioterapia, e pós-graduanda em Direito Médico e Judicialização da Saúde pela UFPE/ESMAPE.
