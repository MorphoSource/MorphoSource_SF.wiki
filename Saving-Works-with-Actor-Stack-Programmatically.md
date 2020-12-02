Save a single Taxonomy work t with actor stack (replace admin_user_id with specific user ID):

`Hyrax::CurationConcern.actor.update(Hyrax::Actors::Environment.new(Taxonomy.new, Ability.new(User.find(admin_user_id)), t.attributes))`

Save all Taxonomy works with actor stack:

`Taxonomy.find_each {|t| Hyrax::CurationConcern.actor.update(Hyrax::Actors::Environment.new(Taxonomy.new, Ability.new(User.find(37)), t.attributes)) }`

Change model name as appropriate for other work types.