| Padrões GOFs | Explicação | Classe Aplicada |  
| :---: | --- |  :---: |  
| <b><i>Factory Method</i></b> | O padrão <i>Factory Method<i> foi utilizada na construção na criação das <i>Tasks</i> de aluno e matéria | TaskFactory |
| <b><i>Observer</i></b> | Este padrão foi focado na notificação das notificações sobre alterações no número de faltas nas disciplinas do aluno. Este padrão é uma adaptação para o contexto desse projeto| StudentSubject |
| <b><i>Composite</i></b> | Utilizado na forma como foi elaborada a construção da biblioteca | Library <br> Material <br> ExercicesList <br> Ebook |
| <b><i>Command</i></b> | O padrão command foi aplicado através da utilização do componente HttpRequest do próprio <i>Django</i>, que encapsula um request em um objeto, sendo aplicado em todas as classes <i>based views</i> da aplicação e evidenciado na view de users | LoginView <br> LogoutView <br> UpdateView <br> DeleteView |

## Diagramas dos padrões

### Factory Method

![Factory Method](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/factory.png) 

<p align="middle">Figura 1: Diagrama do Factory Method</p>

[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/factory.png) 

### Observer

![Observer](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/observer.png) 

<p align="middle">Figura 2: Diagrama do Observer</p>

[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/observer.png) 

### Composite

![Composite](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/composite.png) 

<p align="middle">Figura 3: Diagrama do Composite</p>

[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/composite.png) 

### Command

![Command](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/command.png) 

<p align="middle">Figura 4: Diagrama do Command</p>

[Clique aqui para visualizar a imagem maior](https://raw.githubusercontent.com/wiki/Desenho-Grupo2/welcometotheDjango/imgs/command.png) 