## USER:    
### MVP
1. As a user, I want to be able to create an account so I can share my recipes with the world.    
    - implement django registration
    - 2 - 4 hours
2. As a user, I want to be able to logout of my account so that my roommate doesn't upload terrible recipes under my account.    
    - implement django registration
    - 1 hour
3. As a user, I want to go to the homepage and see the most recent recipes, so I can stay up date on the latest recipes.    
    - 2 - 4 hours
4. As a user, I want to be able to create and save a new recipe so I can demonstrate my kitchen prowess.     
    - 4 hours
    - requires elastic count of new ingredient model instances
5. As a user, I want to be able to edit my recipes in case I make a mistake when I created it.    
    - 4 - 6 hours
    

### STRETCH:    
- As a user, I want to go the homepage and see trending recipes    
    - 4 hours
- As a user I want to be able to create a variation of an existing recipe, because my way is better.     
    - 8 hours
- As a user, I want to be able to tag my recipes    
    - adding another app, the tap app
    - 8 hours
- As a user, I want to go to the home page and see an index of recipe tags and be able to navigate to subsets of recipes so I only see the kind of recipes I am looking for.    
    - 6 - 8 if tags in place
- As a user, I want to be able to type in a search term to be able to explore other ingredients
    - 8+ hours
    - separate, pre-built tool
- As a user, I want to be able to favorite and to save recipes into my recipe bin/box/book so I can easily find them later.    
    - 2 - 4 hours
- As a user, I want to be able to indicate preferred and disliked ingredients on my profile to facilitate recipe exploration.     
    - 1 hour to implement model field
    - 4 - 8 hours to use that field to filter querysets
- As a user, I want to control if my recipe is public or private so that I have the option to share with the world or hoard knowledge for myself.    
    - 1 hour to implement model field
    - 4 - 8 hours to use that field to filter querysets


## DEVELOPER:
- \0: As a developer, I want to practice good git hygiene.

- \0: As a developer, I want to use a TDD approach to define problem spaces and build robust code.
    - ongoing

- \1: As a developer, I want an achievable MVP    
    - 2 days

- \1: As a developer, I want to have a live Django app on an EC2 instance by the end of day one.    
    - 4 hours

- \1: As a developer, I want to use 'through' to add measurements to the many to many relationship between recipes and ingredients    
    - 2 - 4 hours

- \1: As a developer, I want clearly defined models in place on day 2.  
    - 1 day

- \1: As a developer, I want to implement bootstrap so I can avoid excessive front end config work.
    - 2 - 4 hours, and ongoing

- \2: As a developer, I want 2 EC2 instances. 1 for staging and confirming the app functions as expected, and another to be the production environment.    
    - 4 hours

- \2: As a developer, I want to have clean separation of applications.    
    - 1 hour

- \2: As a developer, I want to understand and use a self-referential database relationship.    
    - 1 - 2 hours

- \2: As a developer, I want to use the Django-Registration add on to handle user registration.
    - 2 - 4 hours max

- \2: As a developer, I want to use a base template to carry the brand and some elements across all pages.  
    - 1 - 3 hours

- \2: As a developer, I want to know how to create a variable number of models (ingredients) at the same time I am creating another model instance (recipe).  
    - 4 hours

- \3: As a developer, I want to use class based views to let Django do the magic. Except if editing 2 models with 1 form.    
    - continuous, on-going
