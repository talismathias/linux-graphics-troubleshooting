# linux-graphics-troubleshooting
📑 Gestão de Crise e Resolução de Incidentes em Ambiente de Produção Ativo
Mitigação de Downtime Emergencial via Transição de Servidor Gráfico (Xorg para Wayland)

    • Descrição do Projeto: Atuação emergencial de suporte e administração de sistemas para restaurar a operacionalidade de uma estação de trabalho Linux (Xubuntu) utilizada em ambiente crítico de educação (docência), sem disponibilidade de janela de manutenção para formatação ou backup de longo prazo.

    • Ação Estratégica:
        ◦ Após falha catastrófica na camada do servidor gráfico Xorg devido a conflitos de pacotes, foi realizado o diagnóstico e isolamento do erro via console (TTY).
        ◦ Como solução de contorno de alta eficiência para evitar a perda de prazos do usuário, contornou-se a camada quebrada do Xorg através do direcionamento do ecossistema gráfico para o protocolo Wayland (via Kernel Mode Setting – KMS).

    • Resultado: Restauração imediata do ambiente de trabalho e da interface do usuário em menos de uma hora, estendendo o ciclo de vida operacional do sistema por meses até o encerramento do período letivo, garantindo o Zero Data Loss (zero perda de dados).

    • Tecnologias Utilizadas: Linux (Xubuntu), Troubleshooting de Xorg Logs, Protocolo Wayland, Kernel Mode Setting (KMS), Administração de TTY/Console.

