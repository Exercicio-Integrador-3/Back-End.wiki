###  Interface do JPA segue o padrão <Entidade>RepositoryJPA.
Ex: 
`public interface ContratoRepositoryJPA extends CrudRepository<Contrato, Long> {`
    
`}`



### Interface do padrão repository segue o padrão <Entidade>Repository.
Ex:
`public interface ContratoRepository{`
    `public void insert(Contrato contrato);`
`}`



### Implementação do padrão repository segue o padrão <Entidade>ImplRepository.
Ex:
`public class ContratoImplRepository implements ContratoRepository {`

    `@Override`
    `public void insert(Contrato contrato) {`
        `// TODO Auto-generated method stub`
        `throw new UnsupportedOperationException("Unimplemented method 'insert'");`
    `}`
    
`}`



