# 🚀 Resumo do Lab – Criação e Gerenciamento de Máquinas Virtuais no Azure

Durante este lab aprendi a criar e gerenciar **Máquinas Virtuais no Azure**, explorando recursos que otimizam desempenho, segurança e custos.  

---

## 📌 Principais Aprendizados

### 🖥️ Criação de VMs
- Possibilidade de criar máquinas **Linux e Windows** já com serviços instalados (ex.: banco de dados, Redis).  
- Utilização de **imagens pré-preparadas** para acelerar a configuração de ambientes corporativos.  

### 🌍 Alta Disponibilidade
- Uso de **zonas de disponibilidade**, que permitem replicação e maior resiliência das VMs.  

### ⚖️ Escalabilidade
- Configuração de **escala manual e automática**.  
- Definição de recursos como CPU, número de instâncias e tempo de consulta (valor padrão inicial é **10**).  

### 💸 Instâncias Spot
- VMs de baixo custo para **testes e desenvolvimento**.  
- Podem ser desalocadas se outro cliente pagar valor cheio → não recomendado para **produção**.  

### 💾 Discos
- Adição de discos durante a criação.  
- Importante marcar **“Excluir com a VM”** para evitar **discos órfãos** e custos extras.  

### 🌐 Rede
- Definição de **faixas de IP, redes e sub-redes**.  
- Marcar a opção **“Excluir NIC com a VM”** para não gerar cobranças desnecessárias após exclusão.  

### ⚙️ Gerenciamento
- **Desligamento automático** com aviso prévio (possível cancelar).  
- **Agendamento de backups**.  
- Configuração de **alertas de monitoramento**.  
- Inclusão de **agente de segurança** direto pelo portal.  

### 👥 Área de Trabalho Virtual
- Criação de um **ambiente compartilhado** para vários colaboradores.  
- Uso de **pools de instâncias** com balanceamento de carga.  
- Definição da quantidade de usuários por máquina.  

### 🛠️ Aplicações e Funções
- Criação de aplicações com suporte a **.NET, Python e outras linguagens**.  
- Execução em nível de **SO** ou apenas como **aplicação**.  

---

## ✅ Conclusão
O lab mostrou como o **Azure** oferece flexibilidade, segurança e economia no gerenciamento de máquinas virtuais.  
Com boas práticas (como excluir discos e NICs junto às VMs e usar instâncias spot apenas em testes), é possível **evitar custos desnecessários** e garantir **alta disponibilidade**.  



