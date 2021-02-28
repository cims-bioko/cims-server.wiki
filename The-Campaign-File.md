The following article describes the makeup of a CIMS campaign file.

## Basic Structure

Before we dive into the more technical aspects of campaign files, it may help to understand the basic structure. A campaign file is simply a normal zip archive containing three directories: mobile, server, and shared. The mobile directory contains code and resources meant to be used from the mobile app. The server directory similarly contains code and resources meant to be used from the server app. The shared directory contains code and resources meant to be used from both the server and mobile app.

### The Mobile Directory

Within the mobile directory only one file is required: init.js. The file must contain a javascript module definition conforming to the CommonJS format. The init module, as any CommonJS module, can further reference additional CommonJS modules by using the require function. This allows for campaign authors to organize the campaign code in whatever way makes sense for the campaign's functionality. 

When a campaign is loaded by the mobile application, it loads mobile/init.js and extracts three definitions from the exported module: hierarchy, navmods, and adminSecret.

### Hierarchy

The exported hierarchy from the init module must be a Hierarchy object. One can be created using the 'new' operator. Below is a simple example:

```javascript
/*
 * Here we use a simple array to model the levels to keep the example simple. 
 * The author is free to use whatever data structures they wish. Note that 
 * the last two levels of a hierarchy must be household and individual. This
 * restriction may not be necessary in the future.
 */
const levels = [ 'map', 'sector', 'household', 'individual' ];

/**
 * Here we create the hierarchy object.
 */
const hierarchy = new Hierarchy({

  /**
   * This function returns a mapping of level name to label name. 
   * The app uses this to lookup translated labels for the levels.
   */
  getLevelLabels() { 
    return { 
      map: 'map.label', 
      sector: 'sector.label',
      household: 'household.label',
      individual: 'individual.label' 
    };
  },

  /**
   * This function returns level names that are not built-in. This essentially 
   * means all levels up to household and individual. Ordered top to bottom.
   */
  getAdminLevels() { 
    return [ 'map', 'sector' ];
  },

  /**
   * This function returns all level names, ordered top to bottom.
   */
  getLevels() { 
    return levels;
  },

  /**
   * This function returns the level above the specified child in the hierarchy.
   * It returns undefined if there is no parent.
   */
  getParentLevel(child) {
    const childIndex = levels.indexOf(child);
    if (childIndex > 0) {
      return levels[childIndex-1];
    }
  }
});

/*
 * Here we export the hierarchy object so other modules, or the app, can import it.
 * When exporting it from the init module, it must be exported as 'hierarchy' for
 * the application to load it.
 */
exports.hierarchy = hierarchy;
```

### Navigation Modules

A campaign author creates campaign modules for the app by creating and exporting navigation modules in a campaign file. The following is an example:

```javascript

// FormBuilder used to populate form when launcher is used.
const sampleBuilder = new FormBuilder({
  build(doc, ctx) {
  } 
});

// FormConsumer used to consume completed forms.
const sampleConsumer = new FormConsumer({
 consume(doc, ctx) {
   return false;
 }
});

const sampleFormatter = new FormFormatter ({
  format(doc) {
    return new FormDisplay({
      getFieldWorker() { return doc.fieldworker; },
      getEntity() { return doc.entity; },
      getDateTimeCollected() { return doc.collected; },
      getExtra1() { return doc.extra1; },
      getExtra2() { return doc.extra2; }
    });
  }
});

const sampleItemFormatters = { 
  "individual": new ItemFormatter({
    format(i) {
      const a = JSON.parse(i.attrs) || {};
      return new ItemDetails({
        getBanner() { return i.extId; },
        getSections() { return [
          new DetailsSection({
            getBanner() { return $msg.personal_details; },
            getDetails() { 
              const d = {};
              /* 
                The $msg map are translations in the shared/strings*.properties files.
                The object keys are the labels and the assigned values are the corresponding values.
               */
              d[$msg.name] = Individual.getFullName(i);
              d[$msg.other_names] = i.otherNames;
              d[$msg.gender] = gender[i.gender];
              d[$msg.language_preference] = language[a.language];
              d[$msg.nationality] = nationality[a.nationality];
              d[$msg.date_of_birth] = i.dob;
              d[$msg.uuid] = i.uuid;
              d[$msg.status] = status[a.status];
              d[$msg.relationship_to_head] = relationship[a.home_role];
              return d;
            }
          }),
          new DetailsSection({
            getBanner() { return $msg.contact_details; },
            getDetails() {
              const d = {};
              d[$msg.personal_phone_number] = a.phone1;
              d[$msg.other_phone_number] = a.phone2;
              d[$msg.point_of_contact] = a.contact_name;
              d[$msg.point_of_contact_phone_number] = a.contact_phone;
              return d;
            }
          })
        ]
      });
    }
  });
}

const sampleFormatter = new HierFormatter({ 
  formatItem(item) {
    const wrapped = item.wrapped;
    return new HierItemDisplay({
      getHeading() { return wrapped.name; },
      getSubheading() { return wrapped.extId; },
      getDetails() {
        const d = {};
        const attrs = JSON.parse(item.attrs) || {};
        d[$msg.other_names] = item.otherNames;
        d[$msg.language_preference] = language[attrs.language];
        return d;
      }
    });
  } 
});

// Pointless since it's also the default, but you can have different formatters here.
const sampleHierFormatters = {
  "sector": sampleFormatter;
};

// Binding is used to connect a form, a label, builder, and consumer with a simple name.
const sampleBinding = new Binding({
  getName() { return 'sample'; },
  getForm() { return 'sample_form_id'; },
  getLabel() { return $msg['binding.label']; },
  getBuilder() { return sampleBuilder; },
  getConsumer() { return sampleConsumer; },
  getFormatter() { return sampleFormatter; }
});

// Launcher is used to connect a binding to a launch button in the hierarchy.
const sampleLauncher = new Launcher({
  getLabel() { return $msg['launcher.label']; },
  relevantFor(ctx) { return ctx.currentFieldWorker.firstName == 'Brent'; },
  getBinding() { return sampleBinding; }
});

const bindings = {
  sample: sampleBinding
};

const launchers = {
  household: [ sampleLauncher ]
};

/*
 * This is where everything comes together. We now have everything to create the module object.
 */
const navmod = new NavigatorModule({

  /**
   * This function returns a unique name for the module.
   */
  getName() { return 'sample'; },

  /**
   * This function returns a translated title for the module. 
   * $msg is a special object that looks up translations based
   * on the current locale.
   */
  getActivityTitle() { return $msg['sample.label']; },

  /**
   * This function returns a translated title for the module 
   * as shown on the fieldworker home screen.
   */
  getLaunchLabel() { return $msg['sample.launchLabel']; },

  /**
   * This function returns a translated description for the module
   * as shown on the fieldworker home screen.
   */
  getLaunchDescription() { return $msg['sample.launchDescription']; },

  /**
   * This function returns a mapping of form binding name to a corresponding
   * Binding object. 
   */
  getBindings() { return bindings; },

  /**
   * This function returns a list of Launcher objects that should be used at
   * the named hierarchy level.
   */
  getLaunchers(level) { return launchers[level] || []; },

  /**
   * This function returns an item formatter for items at the given hierarchy level.
   */ 
  getItemFormatter(level) { return sampleItemFormatters[level] || null; },

  /**
   * This function returns an hierarchy item formatter for items at the given hierarchy level.
   */
  getHierFormatter(level) { return sampleHierFormatters[level] || sampleHierFormatter; }

});

/*
 * Here we export the navigation modules as an array. When exporting it from
 * the init module, the array must be exported as 'navmods' for the application to load it.
 */
exports.navmods = [ navmod ];
```

### Admin Secret

To protect certain functions in the application, a campaign author can specify an administrative secret.

```javascript
/*
 * This is how you export an administrative secret from the init module.
 */
exports.adminSecret = "1234"; 
```

### A Working Example

In case you are looking to start a simple campaign from scratch, you can download [a sample campaign file](files/campaign.zip "Sample campaign file") here.
