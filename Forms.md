## Adding Single-Value Fields to a Work

Based on https://github.com/pulibrary/plum

Fields are all stored as multi-valued, but can be limited to one entry via forms.

To restrict some fields of your work to single-value:
1. In app/forms/hyrax/generic_work_form.rb 
    * Add `include SingleValuedForm` (references app/forms/single_valued_form.rb)
    * Add `class_attribute :single_value_fields`
    * Add `self.single_valued_fields = [ :list, :single, :value, :fields, :here]`
2. In app/models/concerns/morphosource/genericWork_metadata.rb
    * Remove all occurrences of `multiple: false` from property definitions. 
