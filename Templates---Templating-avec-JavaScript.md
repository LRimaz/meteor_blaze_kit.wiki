# Templates

A nouveau je ne vais pas aller trop dans le détail, mais voici les infos importantes:

1. Pour modifier le contenu d'un template, on utilise généralement des _helpers_: **Template.monTemplate.helpers({})**
2. Pour ajouter des événements (de la même façon qu'on ajouterait un addEventListener), on utilise des _events_: **Template.monTemplate.events({})** 
3. On peut utiliser des Sessions et/ou des variables réactives pour tirer le meilleur parti de la réactivité de Meteor et de Blaze

Documentation:
1. **Helpers**
    *[Tuto](https://www.meteor.com/tutorials/blaze/templates)
    *[Documentation API](https://docs.meteor.com/v1.3.5/api/templates.html)
    *[Using global template helpers](https://themeteorchef.com/tutorials/using-global-template-helpers)
    *[Yout first Meteor App](http://meteortips.com/first-meteor-tutorial/templates/)
2. **Events**
    *[Tuto](https://www.meteor.com/tutorials/blaze/forms-and-events)
    *[Yout first Meteor App](http://meteortips.com/first-meteor-tutorial/events/)
    *[Tutorials point](https://www.tutorialspoint.com/meteor/meteor_events.htm)
    *[Vidéo explicative](https://www.youtube.com/watch?v=7lthvJcEPGU)
3. **Session**
    *[Documentation API](https://docs.meteor.com/api/session.html)
    *[Yout first Meteor App](http://meteortips.com/first-meteor-tutorial/sessions/)
    *[Tutorials point](https://www.tutorialspoint.com/meteor/meteor_session.htm)
4. **Reactive-var / Reactive-Dict**
    *[Chief's guide to sessions, reactive-var and reactive-dict](https://blog.meteor.com/the-meteor-chef-reactive-dict-reactive-vars-and-session-variables-971584515a27)
    *[Reactive-var doc](https://docs.meteor.com/api/reactive-var.html)
    *[Reactive-dict (Tuto)](https://www.meteor.com/tutorials/blaze/temporary-ui-state)