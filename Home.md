# ESCOLA POLITÉCNICA
## ActiveAge

Professor: Radamés Pereira
Aluno: Bernardo Elias Dal Agnol

Chapecó, 05 de dezembro de 2023.
# 1. Introdução
## 1.1 Resumo do Projeto
A ActiveAge é uma aplicação moderna que se dedica a aprimorar e inovar a qualidade de vida dos idosos, oferecendo uma ampla solução para promover a saúde e o bem-estar em todas as etapas do envelhecimento. Uma das características distintivas dessa aplicação é a capacidade de fornecer programas de exercícios personalizados, concentrados às necessidades individuais de cada usuário. Cada programa é acompanhado de instruções detalhadas e vídeos demonstrativos, o que torna mais fácil para os idosos manterem-se ativos, independentemente de seu nível de condicionamento físico ou mobilidade.
Além disso, a ActiveAge vai além dos programas de exercícios, fornecendo lembretes úteis para garantir que as sessões de exercícios e os cuidados com a saúde sejam mantidos regularmente. Isso é particularmente importante, uma vez que a consistência desempenha um papel fundamental na melhoria da saúde e na prevenção de problemas relacionados à idade, como a perda de força e a mobilidade reduzida. A aplicação também oferece recursos para idosos usuários acompanharem seu progresso ao longo do tempo, o que é motivador e ajuda a manter o foco na saúde. Além disso, a ActiveAge oferece um espaço de comunidade, onde os idosos podem se conectar com outros membros para compartilhar experiências, dicas e obter apoio social. A criação de uma rede de apoio é crucial para o bem-estar mental e emocional, tornando a jornada de envelhecimento mais saudável, ativa e gratificante. Em última análise, a ActiveAge visa ser uma ferramenta vital para promover a independência, a mobilidade e a saúde geral dos idosos, contribuindo para uma vida mais longa e saudável.

![Introdução](https://github.com/bernardodalagnol/bernardo/assets/147007603/b89e3003-2864-4e6d-8080-43fe8b15f825)

@startmindmap
ActiveAge - Melhorando a Saúde e o Bem-Estar dos Idosos
** Descrição da Aplicação *** Solução abrangente para idosos *** Exercícios personalizados *** Lembretes úteis
** Recursos Principais *** Programas de exercícios personalizados **** Instruções detalhadas **** Vídeos demonstrativos *** Acompanhamento de progresso *** Conexão com a comunidade **** Compartilhando experiências **** Suporte social *** Registro de informações de saúde **** Monitoramento médico
** Benefícios *** Promove independência *** Melhora mobilidade *** Bem-estar geral *** Reduz risco de quedas *** Apoio social
** Design Amigável para Idosos *** Exercícios de baixo impacto *** Opções de acessibilidade *** Facilidade de uso da tecnologia
** Resultados Desejados *** Vida mais longa e saudável *** Jornada de envelhecimento ativa e gratificante
@endmindmap
## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
O desenvolvimento da aplicação ActiveAge utilizará as seguintes tecnologias e ferramentas:
Linguagem de Programação: Node.js e TypeScript serão as linguagens principais para o desenvolvimento, proporcionando um código mais robusto e de fácil manutenção. Framework de Front-End: Vue.js será empregado para criar a interface do sistema, aproveitando sua capacidade de construir interfaces de usuário interativas. Framework de Back-End: Express.js será utilizado como o framework do lado do servidor para facilitar o desenvolvimento das API's e lógica de negócios. Banco de Dados: O PostgreSQL será o sistema de gerenciamento de banco de dados escolhido para armazenar e gerenciar os dados do sistema. Ferramentas de Desenvolvimento: Para a gestão do código-fonte e colaboração entre a equipe, serão usadas ferramentas de controle de versão, como Git e GitHub.
## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
Os usuários do aplicativo ActiveAge poderão acessá-lo a partir de diversos dispositivos, incluindo computadores, tablets e smartphones. A plataforma de operação abrange:
Dispositivos de Acesso: O sistema estará acessível através de navegadores web em computadores desktop, bem como em dispositivos móveis, permitindo uma ampla gama de dispositivos para os usuários finais. Sistemas Operacionais: O sistema será compatível com os principais sistemas operacionais, como Windows, macOS, Linux, Android e iOS. Navegadores Web: Será otimizado para funcionar perfeitamente nos principais navegadores, como Google Chrome, Mozilla Firefox, Safari e Microsoft Edge. Conexão à Internet: A operação do sistema dependerá de uma conexão à internet para acessar os recursos centralizados e as funcionalidades de sincronização.
## 1.4 Perspectiva do produto
## 1.4.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
O aplicativo ActiveAge terá diversos modos de operação, permitindo flexibilidade de acesso e uso. Estes métodos incluem:
Front-End Web: Os usuários poderão acessar o sistema a partir de navegadores web em seus dispositivos, seja em computadores ou dispositivos móveis. Aplicativo Móvel: Está prevista a disponibilização de um aplicativo móvel para sistemas Android e iOS, proporcionando uma experiência otimizada em dispositivos móveis. Acesso Stand-Alone: O sistema também será acessível de forma autônoma, não exigindo necessariamente uma conexão constante à internet para funcionalidade básica. Os dados podem ser sincronizados quando a conexão estiver disponível.
## 1.5 Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
O aplicativo ActiveAge desempenha as seguintes funções principais:
R1.1 - Criação e Modificação de Plano de Exercícios: Os usuários poderão criar e modificar planos de exercícios e salvar eles numa agenda pessoal. R1.2 - Alocação de Recursos, Salas e Profissionais: O sistema permitirá a alocação de recursos, salas e profissionais para seus treinamentos diários. R1.3 - Notificações e Lembretes: Os usuários receberão notificações e lembretes para anunciar a hora e o plano de exercícios de cada dia. R1.4 - Sincronização com o Calendário Pessoal: O sistema será capaz de sincronizar com o calendário pessoal dos usuários. R1.5 - Visualização e Busca: Os usuários poderão visualizar suas agendas e buscar seus planos de treino. R1.6 - Prevenção de Conflitos: O sistema ajudará na detecção de possíveis conflitos, como repetição do mesmo exercício no mesmo plano de treino.
## 1.6 Características dos usuários (identificação da deficiência dos usuários para a criação ou melhora do plano de treino de acordo com suas limitações )
As características dos usuários esperados para o aplicativo ActiveAge irão variar, incluindo:
Deficiência ou limitação: os usuários terão que ingressar as especificações corretas no aplicativo para a criação de seu plano. Permissão de Acesso: A permissão de acesso pode variar de acordo com a capacidade mental do usuário. Frequência de Uso: A frequência de uso pode variar de uso diário a esporádico, dependendo das necessidades dos usuários. Nível de Instrução: Os usuários podem variar desde níveis de ensino médio até doutorado.
# 2 Diagramas de casos de uso (Modelo UML de Casos de Uso)
![Screenshot_2](https://github.com/bernardodalagnol/bernardo/assets/147007603/c41d1ff4-eb69-4b34-851c-0048715dee82)

@startuml 
actor "Idoso" as idoso actor "Administrador" as admin
left to right direction skinparam packageStyle rect
rectangle Sistema { idoso --> (LogIn) idoso --> (VisualizarExercicios) idoso --> (ConfigurarPerfil) idoso --> (IniciarSessao) idoso --> (RegistrarProgresso) idoso --> (ConfigurarLembretes) idoso --> (ConectarComunidade)
admin --> (GerenciarPerfis) admin --> (MonitorarAtividades) }
@enduml
![Screenshot_3](https://github.com/bernardodalagnol/bernardo/assets/147007603/cdd17f0e-b9a9-4a0a-8ba2-d5897a158921)

@startuml
start
:Iniciar sesión; if (Usuario válido?) then (Sí) :Mostrar menú principal; if (Seleccionar ejercicio) then (Sí) :Realizar ejercicio; if (Ejercicio completado?) then (Sí) :Registrar progreso; else (No) :Volver a intentar ejercicio; endif else (No) :Salir de la aplicación; endif else (No) :Mostrar mensaje de error; endif
stop

## 2.1 Diagrama de atividades
![Screenshot_4](https://github.com/bernardodalagnol/bernardo/assets/147007603/6767cdc7-8bcc-4a2f-b790-9726e49564b6)

@startuml
|Idoso| start :LogIn; :VisualizarExercicios; :ConfigurarPerfil; :IniciarSessao; :RegistrarProgresso; :ConfigurarLembretes; :ConectarComunidade; |Idoso| |Administrador| :GerenciarPerfis; :MonitorarAtividades; |Administrador|
@enduml

## 2.2 Casos de uso Expandidos
![Screenshot_5](https://github.com/bernardodalagnol/bernardo/assets/147007603/8a1b9f86-53b5-48d5-85d6-65b04b638171)

@startuml
actor "Idoso" as idoso actor "Administrador" as admin
left to right direction skinparam packageStyle rect
rectangle Sistema { idoso --> (LogIn) : Iniciar sesión en el sistema idoso --> (VisualizarExercicios) : Ver lista de ejercicios disponibles idoso --> (ConfigurarPerfil) : Modificar la información del perfil idoso --> (IniciarSessao) : Iniciar una sesión de ejercicios idoso --> (RegistrarProgresso) : Registrar progreso y resultados de ejercicios idoso --> (ConfigurarLembretes) : Configurar recordatorios y alarmas idoso --> (ConectarComunidade) : Participar en la comunidad y comunicarse con otros usuarios
admin --> (GerenciarPerfis) : Administrar perfiles de usuarios admin --> (MonitorarAtividades) : Monitorar actividades y progreso de usuarios }
@enduml

## 2.3 Modelo de classes de análise
![Screenshot_6](https://github.com/bernardodalagnol/bernardo/assets/147007603/86064cff-1210-4416-95d7-34e0885c9734)

@startuml
class Idoso { -id: int -nombre: String -edad: int -genero: String -peso: double -altura: double }
class Administrador { -id: int -nombre: String -correoElectronico: String }
class Sistema { -usuarios: List -administradores: List

+iniciarSesion(usuarioId: int): boolean +obtenerEjerciciosDisponibles(): List +registrarProgreso(usuarioId: int, progreso: Progreso): void +configurarRecordatorios(usuarioId: int, recordatorios: List): void +conectarComunidad(usuarioId: int): void +agregarUsuario(usuario: Idoso): void +eliminarUsuario(usuarioId: int): void +agregarAdministrador(admin: Administrador): void +eliminarAdministrador(adminId: int): void }
class Ejercicio { -id: int -nombre: String -descripcion: String }
class Progreso { -fecha: Date -ejercicioId: int -resultado: String }
class Recordatorio { -id: int -mensaje: String -fechaHora: Date }
Idoso --* Progreso Idoso -- Recordatorio Sistema *-- "1" Idoso Sistema *-- "1" Administrador Sistema *-- "1" Ejercicio
@enduml

## 2.4 Modelo de Domínio
![Screenshot_7](https://github.com/bernardodalagnol/bernardo/assets/147007603/70a3d205-ee8f-4875-afd6-006b4f077c1e)

# 3 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
Nesta seção, descreveremos os fluxos dos casos de uso para o aplicativo ActiveAge. @startuml
package "Dominio de Ejercicios para Personas Mayores" { class Usuario { -id: int -nombre: String -edad: int -genero: String -peso: double -altura: double }
class Administrador { -id: int -nombre: String -correoElectronico: String }
class Ejercicio { -id: int -nombre: String -descripcion: String }
class Progreso { -fecha: Date -resultado: String }
class Recordatorio { -id: int -mensaje: String -fechaHora: Date }
Usuario -- Progreso Usuario -- Recordatorio }
@enduml

## 3.1 Diagrama de Sequências
![Screenshot_8](https://github.com/bernardodalagnol/bernardo/assets/147007603/da615a4d-6db8-4e70-9a19-3e53b6755980)
Diagrama de Atividades: O diagrama de atividades representa o fluxo de trabalho ou o conjunto de ações que um usuário ou sistema segue para realizar uma tarefa ou função específica. Neste contexto do aplicativo ActiveAge, o diagrama de atividades demonstra o processo que um usuário segue ao interagir com o sistema para gerenciar seus compromissos e eventos. @startuml
actor "Idoso" as idoso boundary "Sistema" as sistema entity "Base de Datos" as database
activate idoso activate sistema activate database
idoso -> sistema: Ingresar credenciales sistema -> database: Verificar credenciales database --> sistema: Credenciales válidas sistema --> idoso: Sesión iniciada
deactivate idoso deactivate sistema deactivate database
@enduml

## 3.2 Diagrama de Estado
![Screenshot_9](https://github.com/bernardodalagnol/bernardo/assets/147007603/c055cab1-05cb-445d-a2b1-1a3106cb25da)

@startuml
[*] --> NoAutenticado : Iniciar NoAutenticado --> Autenticado : Iniciar Sesión Autenticado --> Autenticado : Realizar Actividad Autenticado --> Autenticado : Configurar Perfil Autenticado --> NoAutenticado : Cerrar Sesión
state NoAutenticado { [*] --> EsperandoInicioSesion : Esperando EsperandoInicioSesion --> Autenticado : Iniciar Sesión }
state Autenticado { [*] --> EsperandoAccion : Esperando EsperandoAccion --> RealizandoActividad : Realizar Actividad EsperandoAccion --> ConfigurandoPerfil : Configurar Perfil RealizandoActividad --> EsperandoAccion : Finalizar Actividad ConfigurandoPerfil --> EsperandoAccion : Guardar Cambios }
@enduml

3.3 Diagrama de Componentes
![Screenshot_10](https://github.com/bernardodalagnol/bernardo/assets/147007603/33910715-128f-40be-b7c3-1876a78539ac)

@startuml
!define RECTANGLE class
package "Sistema de Gestión de Ejercicios" {
[WebApp] as webapp [Servidor de Aplicación] as appserver [Base de Datos] as database [Módulo de Autenticación] as authmodule [Módulo de Ejercicios] as exercisemodule [Módulo de Notificaciones] as notificationmodule
webapp -- appserver appserver -- database appserver -- authmodule appserver -- exercisemodule appserver -- notificationmodule }
@enduml
Atividade Inicial: Esta é a atividade de início do processo. Ela representa a ativação da aplicação "ActiveAge" por parte do usuário. Escolha de Programa de Exercícios: Nesta atividade, o usuário toma a decisão sobre qual programa de exercícios deseja seguir. Pode envolver a escolha entre diferentes tipos de exercícios, como aeróbicos, treinamento de força, ioga, etc. Personalização de Exercícios: Se o usuário optar por personalizar seu programa, ele pode ajustar os exercícios de acordo com suas necessidades específicas. Isso pode incluir a definição de níveis de dificuldade, a escolha de exercícios específicos ou a adaptação com base em condições de saúde. Realização de Exercícios: Nesta atividade, o usuário executa os exercícios selecionados, seguindo as instruções detalhadas e vídeos demonstrativos fornecidos pela aplicação. Pode incluir a realização de exercícios de baixo impacto adequados para idosos. Registro de Informações de Saúde: Os usuários podem registrar informações de saúde, como pressão arterial, frequência cardíaca, níveis de glicose, peso, etc. Isso ajuda a monitorar a saúde geral dos usuários ao longo do tempo. Monitoramento de Progresso: A aplicação monitora o progresso do usuário em relação aos exercícios e à saúde. Pode incluir o acompanhamento de melhorias na condição física e saúde geral. Lembretes e Notificações: A aplicação fornece lembretes úteis para incentivar os usuários a realizar suas sessões de exercícios e cuidados com a saúde. Isso ajuda a manter a consistência nas atividades. Conexão com a Comunidade: Os usuários podem se conectar com outros membros da comunidade dentro da aplicação. Eles podem compartilhar suas experiências, dicas e oferecer suporte social uns aos outros. Fim do Processo: Esta atividade marca o encerramento do processo. O processo é encerrado quando o usuário termina suas atividades na aplicação, como exercícios e interações sociais, ou quando fecha a aplicação.
Estes casos de uso representam as principais funcionalidades do sistema, fornecendo aos usuários a capacidade de gerenciar eficazmente seus compromissos e melhorar a organização e produtividade.













