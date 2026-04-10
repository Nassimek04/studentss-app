# Activité Pratique N°2 - JPA Hibernate Spring Data

## Description
Ce projet illustre l'utilisation de JPA, Hibernate et Spring Data pour la gestion des entités avec Spring Boot.

## Technologies utilisées
- Java 17
- Spring Boot 4.0.5
- Spring Data JPA
- Hibernate
- H2 Database (développement)
- MySQL (production)
- Lombok
- Maven

## Structure du projet
- `entities` : Entité JPA Product
- `repository` : Interface JPA Repository
- `web` : REST Controller

## Entité Product
```java
@Entity
public class Product {
    @Id @GeneratedValue
    private Long id;
    private String name;
    private double price;
    private int quantity;
}
```

## Opérations testées
- ✅ Ajouter des produits
- ✅ Consulter tous les produits
- ✅ Consulter un produit par ID
- ✅ Chercher des produits
- ✅ Mettre à jour un produit
- ✅ Supprimer un produit

## API REST
| Méthode | URL | Description |
|---|---|---|
| GET | /products | Liste tous les produits |
| GET | /products/{id} | Consulter un produit |

## Migration H2 vers MySQL
- ✅ H2 (développement) : `jdbc:h2:mem:products-db`
- ✅ MySQL (production) : `jdbc:mysql://localhost:3306/products-db`

## Auteur
**Nassime Khatib** - EMSI
