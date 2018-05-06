| Padrões GOFs | Explicação | Classe Aplicada |  
| :---: | --- |  :---: |  
| <b><i>Factory Method</i></b> | O padrão <i>Factory Method<i> foi utilizada na construção na criação das <i>Tasks</i> de aluno e matéria | TaskFactory |
| <b><i>Observer</i></b> | Este padrão foi focado na notificação das notificações sobre alterações no número de faltas nas disciplinas do aluno| StudentSubject |
| <b><i>Composite</i></b> | Utilizado na forma como foi elaborada a construção da biblioteca | Library <br> Material <br> ExercicesList <br> Ebook |
| <b><i>Template Method</i></b> | Este padrão é aplicado sobre as classes <i>based views</i>. Essas classes são do framework <i>Django</i> e permite a sobreescrita do método <i>template</i> |
| <b><i>Command</i></b> | O padrão command foi aplicado através da utilização do componente HttpRequest do próprio <i>Django</i>, que encapsula um request em um objeto, sendo aplicado em todas as classes <i>based views</i> da aplicação e evidenciado na view de users | 