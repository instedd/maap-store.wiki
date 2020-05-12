# Updating an existing country instance

At this moment, releases of new versions of Maap Store are published according to
lifecycles of collector's projects (https://github.com/instedd/maap-collector/projects), usually grouping a 
couple of features and bug fixes on each iteration. 

Each release is named following `Semantic Versioning` technique (`<Major.Minor.Patch>` format).

## Updating docker image

Images are updated during `Travis` builds according to ManasTech's [`build.sh`](https://raw.githubusercontent.com/manastech/ci-docker-builder/3fee09cce08175cfd76a246dd95112686939fb9c/build.sh) script.
Whenever a commit with an associated tag and/or a commit belonging to either `master` or a branch prefixed by `release/`
is pushed, a new version of the image is uploaded to https://hub.docker.com/r/instedd/maap-store/tags.

## Upgrading containers in Rancher

Once images are successfully updated, `app` and `worker` containers are upgraded for each of the targeted country 
instances. Both app and worker containers have to be upgraded because they're based on the same image.
Don't forget to delete the now-out-dated stopped containers after the upgrading process finishes successfully.

## Run pending migrations (if any)

Run `bundle exec rake db:migrate` inside a `web` shell if there is any pending migration. 

# Creating a new country instance 

## Rancher configuration

Steps on Rancher in order to set up a new instance comprises:
1. Add a new stack. We are currently using Rancher's "Add from catalog" functionality for that purpose. In this case, choose "maap-store" catalog.
2. Fill the template. It's highly recommended to copy the values from an existing instance's template, 
being careful of changing the values of the fields that depends on that specific instance such as the name
or database related fields.
3. Create `maap-app-data` and `maap-app-cache` volumes.
4. Launch the new instance.
5. Configure the proxy so that it points `maap-store/web:80`
6. Run `rake db:migrate` and `rake db:seed` inside app container

## Antibiotics

Each country operates on a different set of antibiotics. In order to load them into the country's database, you can tweak 
and reuse the fragment of code in `seeds.rb`:

```
CSV.foreach(
  Rails.root.join('db', 'seeds', "antibiotics.csv"),
  headers: true
) do |row|
  Antibiotic.find_or_create_by(
    name: row['name'].split.map(&:capitalize).join(' '),
    strength_value: row['strength_value'],
    strength_unit: row['strength_unit'],
    form: row['form'].split.map(&:capitalize).join(' '),
    pack_size: row['pack_size'].split.map(&:capitalize).join(' '),
    brand: row['brand'].split.map(&:capitalize).join(' ')
  )
end
```

For that, replace the content of "antibiotics.csv" with the list of antibiotics for the target country,
and change the code to match accessor names with proper column names (the one's that are used in the provided antibiotic list).

# Caveats & Known Issues

Sometimes when starting the server, it complains about a sever already running and 
tell us to check `tmp/pids/server.pid`. If that's so, remove `/app/tmp/pids/server.pid` and restart
the server.

It might happen that when starting a new instance, rails server complains about not having its assets precompiled.
It that's so, precompile them manually by running `rake assets:precompile`. 