# Instalação de uma Máquina Virtual com Ubuntu Desktop no VirtualBox

## Introdução

Máquinas virtuais são ambientes isolados que permitem executar sistemas operacionais completos dentro de outro sistema operacional. Essa tecnologia é amplamente utilizada para estudos, testes de software, desenvolvimento e experimentação, pois possibilita realizar alterações sem comprometer o sistema principal do computador.

O **Oracle VirtualBox** é uma ferramenta gratuita de virtualização que permite criar e executar múltiplas máquinas virtuais em um único equipamento físico. Com ele, é possível instalar diferentes sistemas operacionais, testar configurações, executar aplicações específicas e até simular ambientes de infraestrutura sem a necessidade de computadores adicionais.

Uma das principais vantagens das máquinas virtuais é o isolamento. Problemas ocorridos dentro da máquina virtual não afetam diretamente o sistema hospedeiro, tornando o VirtualBox uma excelente opção para laboratórios de estudo, testes de compatibilidade e aprendizado de novos sistemas operacionais.

Neste tutorial será apresentada a criação de uma máquina virtual utilizando o Oracle VirtualBox e a instalação do sistema operacional Ubuntu Desktop.

---

## Downloads Necessários

### Oracle VirtualBox

Download oficial:

https://www.virtualbox.org/

Tutorial de instalação no Youtube:

[Vídeo de instalação do VirtualBox](https://www.youtube.com/watch?v=-quXUy7VTu4)

### Ubuntu Desktop

Download oficial:

https://ubuntu.com/download/desktop

---

## Criação da Máquina Virtual

Após realizar os downloads do VirtualBox e da imagem ISO do Ubuntu, abra o VirtualBox e siga os passos abaixo.

### 1. Criar uma nova máquina virtual

Clique em **Novo** e defina:

* Nome: `Ubuntu_VM`
* Tipo: Linux
* Versão: Ubuntu (64 bits)

<img width="553" height="469" alt="image" src="https://github.com/user-attachments/assets/b262ddc7-6eb2-42ea-9f75-ee48847292ea" />


---

### 2. Configurar os recursos de hardware

Defina os recursos mínimos para execução do Ubuntu e Antigravity.

* Memória RAM: **4096 MB (4 GB)**
* Processadores: **4 CPUs**
* Disco virtual: **40 GB**

Essas configurações representam os requisitos mínimos para instalação e funcionamento do sistema operacional e Antigravity. Para testes mais pesados a configuração ideal será de:

RAM da VM: 16 GB
CPU: 4 a 8 núcleos
Disco: 60 GB+

Especialmente se você for:

Rodar containers Docker;
Executar múltiplos serviços;
Testar agentes de IA;
Executar bancos de dados localmente.
Atenção ao computador hospedeiro

A regra prática é nunca entregar toda a memória para a VM.

RAM do PC	RAM da VM
8 GB	2–4 GB
16 GB	6–8 GB
32 GB	8–16 GB
64 GB	16–32 GB

Por exemplo, se seu notebook tem 8 GB de RAM, eu colocaria 4 GB na VM e não mais que isso. Se tem 16 GB, colocaria 8 GB.

---

### 3. Finalizar a criação

Após configurar os recursos, clique em **Próximo** até chegar à tela de resumo da máquina virtual.

Verifique as configurações e clique em **Finalizar**.

A máquina virtual será exibida na lista principal do VirtualBox.

Separamos este vídeo no Youtube para ajudar vocês a fazer este passo a passo. Observem quanto aos critérios de configuração dos recursos do Hardware. Observem a capacidade da sua máquina! Caso ela inviabilize a execução do projeto contate-nos. Caso queira mesmo assim seguir os passos nas configurações mínimas orientada para fins educacionais pelo vídeo e sua capacidade computacional permitir, incentivamos o aprendizado.

[Tutorial de instalação do Ubuntu Desktop](https://www.youtube.com/watch?v=qtDBbq_phGA&t=185s)

---

## Configuração da Imagem ISO

Com a máquina virtual criada:

1. Selecione a VM.
2. Clique em **Configurações**.
3. Acesse a seção **Armazenamento**.
4. Selecione a imagem ISO do Ubuntu baixada anteriormente.

Após selecionar a ISO, clique em **Iniciar**.

---

## Ubuntu Inicializado

Após a correção, o Ubuntu Desktop foi carregado com sucesso e a máquina virtual ficou pronta para utilização.

---

## Possíveis Problemas Encontrados

Durante a inicialização foi apresentado um erro relacionado ao controlador gráfico.

Para corrigir:

Feche a máquina virtual.
Acesse Configurações → Tela (Display).
Altere o controlador gráfico para VBoxSVGA.

O VirtualBox estava utilizando VMSVGA, configuração que apresentou incompatibilidade durante a execução do Ubuntu.

---

