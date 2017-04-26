Welcome to the verbena wiki!/*!

 * OS.js - JavaScript Cloud/Web Desktop Platform

 *

 * Copyright (c) 2011-2017, Anders Evenrud <andersevenrud@gmail.com>

 * All rights reserved.

 *

 * Redistribution and use in source and binary forms, with or without

 * modification, are permitted provided that the following conditions are met:

 *

 * 1. Redistributions of source code must retain the above copyright notice, this

 *    list of conditions and the following disclaimer.

 * 2. Redistributions in binary form must reproduce the above copyright notice,

 *    this list of conditions and the following disclaimer in the documentation

 *    and/or other materials provided with the distribution.

 *

 * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND

 * ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED

 * WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE

 * DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR

 * ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES

 * (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;

 * LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND

 * ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT

 * (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS

 * SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

 *

 * @author  Anders Evenrud <andersevenrud@gmail.com>

 * @licence Simplified BSD License

 */



/*eslint valid-jsdoc: "off"*/

(function(WindowManager, Window, GUI, Utils, API, VFS) {

  'use strict';



  function createCreateDialog(title, dir, cb) {

    API.createDialog('Input', {

      value: title,

      message: OSjs.Applications.CoreWM._('Create in {0}', dir)

    }, function(ev, button, result) {

      if ( result ) {

        cb(new VFS.File(Utils.pathJoin(dir, result)));

      }

    });

  }



  /////////////////////////////////////////////////////////////////////////////

  // SHORTCUT DIALOG

  /////////////////////////////////////////////////////////////////////////////



  function IconViewShortcutDialog(item, scheme, closeCallback) {

    Window.apply(this, ['IconViewShortcutDialog', {

      title: 'Edit Launcher',

      icon: 'status/appointment-soon.png',

      width: 400,

      height: 220,

      allow_maximize: false,

      allow_resize: false,

      allow_minimize: false

    }]);



    this.scheme = scheme;

    this.values = {

      path: item.path,

      filename: item.filename,

      args: item.args || {}

    };

    this.cb = closeCallback || function() {};

  }



  IconViewShortcutDialog.prototype = Object.create(Window.prototype);

  IconViewShortcutDialog.constructor = Window;



  IconViewShortcutDialog.prototype.init = function(wm, app) {

    var self = this;

    var root = Window.prototype.init.apply(this, arguments);

    this.scheme.render(this, this._name);



    this.scheme.find(this, 'InputShortcutLaunch').set('value', this.values.path);

    this.scheme.find(this, 'InputShortcutLabel').set('value', this.values.filename);

    this.scheme.find(this, 'InputTooltipFormatString').set('value', JSON.stringify(this.values.args || {}));



    this.scheme.find(this, 'ButtonApply').on('click', function() {

      self.applySettings();

      self._close('ok');

    });



    this.scheme.find(this, 'ButtonCancel').on('click', function() {

      self._close();

    });



    return root;

  };



  IconViewShortcutDialog.prototype.applySettings = function() {

    this.values.path = this.scheme.find(this, 'InputShortcutLaunch').get('value');

    this.values.filename = this.scheme.find(this, 'InputShortcutLabel').get('value');

    this.values.args = JSON.parse(this.scheme.find(this, 'InputTooltipFormatString').get('value') || {});

  };



  IconViewShortcutDialog.prototype._close = function(button) {

    this.cb(button, this.values);

    return Window.prototype._close.apply(this, arguments);

  };



  IconViewShortcutDialog.prototype._destroy = function() {

    this.scheme = null;

    return Window.prototype._destroy.apply(this, arguments);

  };



  /////////////////////////////////////////////////////////////////////////////

  // ICON VIEW

  /////////////////////////////////////////////////////////////////////////////



  function DesktopIconView(wm) {

    var self = this;



    this.dialog = null;

    this.$iconview = null;

    this.$element = document.createElement('gui-icon-view');

    this.$element.setAttribute('data-multiple', 'false');

    //this.$element.setAttribute('no-selection', 'true');

    this.$element.id = 'CoreWMDesktopIconView';

    this.shortcutCache = [];

    this.refreshTimeout = null;



    GUI.Elements['gui-icon-view'].build(this.$element);



    GUI.Helpers.createDroppable(this.$element, {

      onOver: function(ev, el, args) {

        wm.onDropOver(ev, el, args);

      },



      onLeave : function() {

        wm.onDropLeave();

      },



      onDrop : function() {

        wm.onDrop();

      },



      onItemDropped: function(ev, el, item, args) {

        wm.onDropItem(ev, el, item, args);

      },



      onFilesDropped: function(ev, el, files, args) {

        wm.onDropFile(ev, el, files, args);

      }

    });



    this.$iconview = new GUI.ElementDataView(this.$element);

    this.$iconview.on('select', function() {

      if ( wm ) {

        var win = wm.getCurrentWindow();

        if ( win ) {

          win._blur();

        }

      }



    }).on('activate', function(ev) {

      if ( ev && ev.detail ) {

        ev.detail.entries.forEach(function(entry) {

          var item = entry.data;

          var file = new VFS.File(item);

          API.open(file, item.args);

        });

      }

    }).on('contextmenu', function(ev) {

      if ( ev && ev.detail && ev.detail.entries ) {

        self.createContextMenu(ev.detail.entries[0], ev);

      }

    });



    this._refresh();

    this.resize(wm);

  }



  DesktopIconView.prototype.destroy = function() {

    Utils.$remove(this.$element);

    this.refreshTimeout = clearTimeout(this.refreshTimeout);

    this.$element = null;

    this.$iconview = null;



    if ( this.dialog ) {

      this.dialog.destroy();

    }

    this.dialog = null;



    this.shortcutCache = [];

  };



  DesktopIconView.prototype.blur = function() {

    var cel = new GUI.ElementDataView(this.$element);

    cel.set('value', null);

  };



  DesktopIconView.prototype.getRoot = function() {

    return this.$element;

  };



  DesktopIconView.prototype.resize = function(wm) {

    var el = this.getRoot();

    var s  = wm.getWindowSpace();



    if ( el ) {

      el.style.top    = (s.top) + 'px';

      el.style.left   = (s.left) + 'px';

      el.style.width  = (s.width) + 'px';

      el.style.height = (s.height) + 'px';

    }

  };



  DesktopIconView.prototype._refresh = function(wm) {

    var self = this;



    var desktopPath = OSjs.Core.getWindowManager().getSetting('desktopPath');

    var shortcutPath = Utils.pathJoin(desktopPath, '.shortcuts.json');



    this.shortcutCache = [];



    this.refreshTimeout = clearTimeout(this.refreshTimeout);

    this.refreshTimeout = setTimeout(function() {

      VFS.scandir(desktopPath, function(error, result) {

        if ( self.$iconview && !error ) {

          self.$iconview.clear().add(result.map(function(iter) {

            if ( iter.type === 'application' || iter.shortcut === true ) {

              var niter = new VFS.File(iter);

              niter.shortcut = true;



              var idx = self.shortcutCache.push(niter) - 1;



              var file = new VFS.File(iter);

              file.__index = idx;



              return {

                _type: iter.type,

                icon: API.getFileIcon(iter, '32x32'),

                label: iter.filename,

                value: file,

                args: iter.args || {}

              };

            }



            return {

              _type: 'vfs',

              icon: API.getFileIcon(iter, '32x32'),

              label: iter.filename,

              value: iter

            };



          }).filter(function(iter) {

            return iter.value.path !== shortcutPath;

          }));

        }

      });

    }, 150);

  };



  DesktopIconView.prototype._save = function(refresh) {

    var desktopPath = OSjs.Core.getWindowManager().getSetting('desktopPath');

    var path = Utils.pathJoin(desktopPath, '.shortcuts.json');

    var cache = this.shortcutCache;

    var self = this;



    VFS.mkdir(Utils.dirname(path), function(err) {

      VFS.write(path, JSON.stringify(cache, null, 4), function(e, r) {

        if ( refresh ) { // Normally caught by VFS message in main.js

          self._refresh();

        }

      });

    });

  };



  DesktopIconView.prototype.updateShortcut = function(data, values) {

    var o = this.shortcutCache[data.__index];

    if ( o.path === data.path ) {

      Object.keys(values).forEach(function(k) {

        o[k] = values[k];

      });



      this._save(true);

    }

  };



  DesktopIconView.prototype.getShortcutByPath = function(path) {

    var found = null;

    var index = -1;



    this.shortcutCache.forEach(function(i, idx) {

      if ( !found ) {

        if ( i.type !== 'application' && i.path === path ) {

          found = i;

          index = idx;

        }

      }

    });



    return {item: found, index: index};

  };



  DesktopIconView.prototype.addShortcut = function(data, wm, save) {

    (['icon']).forEach(function(k) {

      if ( data[k] ) {

        delete data[k];

      }

    });



    if ( data.type === 'application' ) {

      data.args = data.args || {};

    }



    data.shortcut = true;

    this.shortcutCache.push(data);

    this._save(true);

  };



  DesktopIconView.prototype.removeShortcut = function(data) {

    var o = this.shortcutCache[data.__index];

    if ( o && o.path === data.path ) {

      this.shortcutCache.splice(data.__index, 1);

      this._save(true);

    }

  };



  DesktopIconView.prototype._getContextMenu = function(item) {

    var self = this;

    var mm = OSjs.Core.getMountManager();

    var desktopPath = OSjs.Core.getWindowManager().getSetting('desktopPath');

    var menu = [

      {

        title: API._('LBL_UPLOAD'),

        onClick: function() {

          API.createDialog('FileUpload', {

            dest: desktopPath

          }, function() {

            self._refresh();

          });

        }

      },

      {

        title: API._('LBL_CREATE'),

        menu: [{

          title: API._('LBL_FILE'),

          onClick: function() {

            createCreateDialog('New file', desktopPath, function(f) {

              VFS.write(f, '', function(err) {

                if ( err ) {

                  API.error('CoreWM', API._('ERR_VFSMODULE_MKFILE'), err);

                }

              });

            });

          }

        }, {

          title: API._('LBL_DIRECTORY'),

          onClick: function() {

            createCreateDialog('New directory', desktopPath, function(f) {

              VFS.mkdir(f, function(err) {

                if ( err ) {

                  API.error('CoreWM', API._('ERR_VFSMODULE_MKDIR'), err);

                }

              });

            });

          }

        }]

      }

    ];



    if ( item ) {

      var file = item.data;



      if ( file.type === 'application' ) {

        menu.push({

          title: OSjs.Applications.CoreWM._('Edit shortcut'),

          onClick: function() {

            self.openShortcutEdit(file);

          }

        });

      }



      if ( mm.getRootFromPath(file.path) !== desktopPath  ) {

        menu.push({

          title: OSjs.Applications.CoreWM._('Remove shortcut'),

          onClick: function() {

            self.removeShortcut(file);

          }

        });

      } else {

        menu.push({

          title: API._('LBL_DELETE'),

          onClick: function() {

            VFS.unlink(file, function() {

              //self._refresh(); // Caught by VFS message in main.js

            });

          }

        });

      }

    }



    return menu;

  };



  DesktopIconView.prototype.createContextMenu = function(item, ev) {

    var wm = OSjs.Core.getWindowManager();

    var menu = wm._getContextMenu(item);

    API.createMenu(menu, ev);

  };



  DesktopIconView.prototype.openShortcutEdit = function(item) {

    if ( this.dialog ) {

      this.dialog._close();

    }



    var self = this;

    var wm = OSjs.Core.getWindowManager();



    this.dialog = new IconViewShortcutDialog(item, wm._scheme, function(button, values) {

      if ( button === 'ok' ) {

        self.updateShortcut(item, values);

      }

      self.dialog = null;

    });



    wm.addWindow(this.dialog, true);

  };



  /////////////////////////////////////////////////////////////////////////////

  // EXPORTS

  /////////////////////////////////////////////////////////////////////////////



  OSjs.Applications                          = OSjs.Applications || {};

  OSjs.Applications.CoreWM                   = OSjs.Applications.CoreWM || {};

  OSjs.Applications.CoreWM.DesktopIconView   = DesktopIconView;



})(OSjs.Core.WindowManager, OSjs.Core.Window, OSjs.GUI, OSjs.Utils, OSjs.API, OSjs.VFS);

## Ignore Visual Studio temporary files, build results, and
## files generated by popular Visual Studio add-ons.

# User-specific files
*.suo
*.user
*.userosscache
*.sln.docstates

# User-specific files (MonoDevelop/Xamarin Studio)
*.userprefs

# Build results
[Dd]ebug/
[Dd]ebugPublic/
[Rr]elease/
[Rr]eleases/
x64/
x86/
bld/
[Bb]in/
[Oo]bj/
[Ll]og/

# Visual Studio 2015 cache/options directory
.vs/
# Uncomment if you have tasks that create the project's static files in wwwroot
#wwwroot/

# MSTest test Results
[Tt]est[Rr]esult*/
[Bb]uild[Ll]og.*

# NUNIT
*.VisualState.xml
TestResult.xml

# Build Results of an ATL Project
[Dd]ebugPS/
[Rr]eleasePS/
dlldata.c

# DNX
project.lock.json
artifacts/

*_i.c
*_p.c
*_i.h
*.ilk
*.meta
*.obj
*.pch
*.pdb
*.pgc
*.pgd
*.rsp
*.sbr
*.tlb
*.tli
*.tlh
*.tmp
*.tmp_proj
*.log
*.vspscc
*.vssscc
.builds
*.pidb
*.svclog
*.scc

# Chutzpah Test files
_Chutzpah*

# Visual C++ cache files
ipch/
*.aps
*.ncb
*.opendb
*.opensdf
*.sdf
*.cachefile
*.VC.db
*.VC.VC.opendb

# Visual Studio profiler
*.psess
*.vsp
*.vspx
*.sap

# TFS 2012 Local Workspace
$tf/

# Guidance Automation Toolkit
*.gpState

# ReSharper is a .NET coding add-in
_ReSharper*/
*.[Rr]e[Ss]harper
*.DotSettings.user

# JustCode is a .NET coding add-in
.JustCode

# TeamCity is a build add-in
_TeamCity*

# DotCover is a Code Coverage Tool
*.dotCover

# NCrunch
_NCrunch_*
.*crunch*.local.xml
nCrunchTemp_*

# MightyMoose
*.mm.*
AutoTest.Net/

# Web workbench (sass)
.sass-cache/

# Installshield output folder
[Ee]xpress/

# DocProject is a documentation generator add-in
DocProject/buildhelp/
DocProject/Help/*.HxT
DocProject/Help/*.HxC
DocProject/Help/*.hhc
DocProject/Help/*.hhk
DocProject/Help/*.hhp
DocProject/Help/Html2
DocProject/Help/html

# Click-Once directory
publish/

# Publish Web Output
*.[Pp]ublish.xml
*.azurePubxml
# TODO: Comment the next line if you want to checkin your web deploy settings
# but database connection strings (with potential passwords) will be unencrypted
*.pubxml
*.publishproj

# Microsoft Azure Web App publish settings. Comment the next line if you want to
# checkin your Azure Web App publish settings, but sensitive information contained
# in these scripts will be unencrypted
PublishScripts/

# NuGet Packages
*.nupkg
# The packages folder can be ignored because of Package Restore
**/packages/*
# except build/, which is used as an MSBuild target.
!**/packages/build/
# Uncomment if necessary however generally it will be regenerated when needed
#!**/packages/repositories.config
# NuGet v3's project.json files produces more ignoreable files
*.nuget.props
*.nuget.targets

# Microsoft Azure Build Output
csx/
*.build.csdef

# Microsoft Azure Emulator
ecf/
rcf/

# Windows Store app package directories and files
AppPackages/
BundleArtifacts/
Package.StoreAssociation.xml
_pkginfo.txt

# Visual Studio cache files
# files ending in .cache can be ignored
*.[Cc]ache
# but keep track of directories ending in .cache
!*.[Cc]ache/

# Others
ClientBin/
~$*
*~
*.dbmdl
*.dbproj.schemaview
*.pfx
*.publishsettings
node_modules/
orleans.codegen.cs

# Since there are multiple workflows, uncomment next line to ignore bower_components
# (https://github.com/github/gitignore/pull/1529#issuecomment-104372622)
#bower_components/

# RIA/Silverlight projects
Generated_Code/

# Backup & report files from converting an old project file
# to a newer Visual Studio version. Backup files are not needed,
# because we have git ;-)
_UpgradeReport_Files/
Backup*/
UpgradeLog*.XML
UpgradeLog*.htm

# SQL Server files
*.mdf
*.ldf

# Business Intelligence projects
*.rdl.data
*.bim.layout
*.bim_*.settings

# Microsoft Fakes
FakesAssemblies/

# GhostDoc plugin setting file
*.GhostDoc.xml

# Node.js Tools for Visual Studio
.ntvs_analysis.dat

# Visual Studio 6 build log
*.plg

# Visual Studio 6 workspace options file
*.opt

# Visual Studio LightSwitch build output
**/*.HTMLClient/GeneratedArtifacts
**/*.DesktopClient/GeneratedArtifacts
**/*.DesktopClient/ModelManifest.xml
**/*.Server/GeneratedArtifacts
**/*.Server/ModelManifest.xml
_Pvt_Extensions

# Paket dependency manager
.paket/paket.exe
paket-files/

# FAKE - F# Make
.fake/

# JetBrains Rider
.idea/
*.sln.iml

#Introduction 
TODO: Give a short introduction of your project. Let this section explain the objectives or the motivation behind this project. 

#Getting Started
TODO: Guide users through getting your code up and running on their own system. In this section you can talk about:
1.	Installation process
2.	Software dependencies
3.	Latest releases
4.	API references

#Build and Test
TODO: Describe and show how to build your code and run the tests. 

#Contribute
TODO: Explain how other users and developers can contribute to make your code better. 

If you want to learn more about creating good readme files then refer the following [guidelines](https://www.visualstudio.com/en-us/docs/git/create-a-readme). You can also seek inspiration from the below readme files:
- [ASP.NET Core](https://github.com/aspnet/Home)
- [Visual Studio Code](https://github.com/Microsoft/vscode)
- [Chakra Core](https://github.com/Microsoft/ChakraCore)

#!/usr/bin/env ruby

require 'fileutils'
require 'json'
require 'date'
require 'yaml'

FileUtils.mkdir_p("_posts")
FileUtils.mkdir_p("_drafts")

$json = JSON.parse File.read(ARGV.pop), symbolize_names: true

unless $json[:data].nil?
  posts = $json[:data][:posts]
else
  posts = $json[:db].first[:data][:posts]
end

def there_are_tags?
  @tags ||=
    $json[:db] &&
    $json[:db].first[:data][:posts_tags] &&
    $json[:db].first[:data][:tags]
end

@imported = Hash.new(0)

class Post
  # the source of the post
  attr_reader :post

  def initialize post
    @post = post
  end

  def import
    puts "Importing #{ filename }"
    File.write filename, full_body
  end

  def draft?
    post[:status] == 'draft'
  end

  private

  def folder
    draft? ? '_drafts' : '_posts'
  end

  def filename
    File.join folder, basename
  end

  def date
    case post[:published_at]
    when String
      DateTime.parse(post[:published_at])
    when Integer
      Time.at(post[:published_at] / 1000).utc.to_datetime
    end
  end

  def front_matter
    front_matter_hash = {
      'layout' => "post",
      'title'  => post[:title]
    }
    unless draft?
      front_matter_hash['date'] = date.strftime('%Y-%m-%d %H:%M:%S') if date
    end
    front_matter_hash['tags'] = tags if tags && !tags.empty?
    front_matter_hash
  end

  def slug
    post[:slug]
  end

  def tags
    if there_are_tags?
      post_tags = $json[:db].first[:data][:posts_tags].select do |pt|
        pt[:post_id] == post[:id]
      end
      tags_ids = post_tags.map { |pt| pt[:tag_id] }
      tags = $json[:db].first[:data][:tags].select do |t|
        tags_ids.include? t[:id]
      end
      tags.map { |t| t[:slug] }
    end
  end

  def full_body
    front_matter.to_yaml + "---\n\n" + post[:markdown]
  end

  def basename
    if draft?
      "#{ slug }.markdown"
    else
      "#{ date.strftime('%Y-%m-%d') }-#{ slug }.markdown"
    end
  end
end

posts.each do |post|
  post = Post.new post
  post.import
  @imported[:posts] += 1
  @imported[:drafts] += 1 if post.draft?
end

puts "#{ @imported[:posts] } posts imported ( #{ @imported[:drafts] } draft )"


{
    "db": [
        {
            "meta": {
                "exported_on": 1424346829618,
                "version": "003"
            },
            "data": {
                "posts": [
                    {
                        "id": 1,
                        "uuid": "ccb64228-dfbd-49e6-a02f-f4cf4651c4fd",
                        "title": "Welcome to Ghost",
                        "slug": "welcome-to-ghost",
                        "markdown": "You're live!",
                        "html": "<p>You're live!</p>",
                        "image": null,
                        "featured": 0,
                        "page": 0,
                        "status": "published",
                        "language": "en_US",
                        "meta_title": null,
                        "meta_description": null,
                        "author_id": 1,
                        "created_at": 1424346554951,
                        "created_by": 1,
                        "updated_at": 1424346554951,
                        "updated_by": 1,
                        "published_at": 1424346554966,
                        "published_by": 1
                    },
                    {
                        "id": 2,
                        "uuid": "287617c1-572e-43e1-8a3c-f7ad0d7bb71e",
                        "title": "new_post",
                        "slug": "new_post",
                        "markdown": "some test text\n\n    some code\n    \nfarewell",
                        "html": "<p>some test text</p>\n\n<pre><code>some code\n</code></pre>\n\n<p>farewell</p>",
                        "image": null,
                        "featured": 0,
                        "page": 0,
                        "status": "published",
                        "language": "en_US",
                        "meta_title": null,
                        "meta_description": null,
                        "author_id": 1,
                        "created_at": 1424346744945,
                        "created_by": 1,
                        "updated_at": 1424346784919,
                        "updated_by": 1,
                        "published_at": 1424346784919,
                        "published_by": 1
                    },
                    {
                        "id": 3,
                        "uuid": "7beab6be-116a-45da-8a0d-7143ef74f952",
                        "title": "test draft",
                        "slug": "test-draft",
                        "markdown": "Something here",
                        "html": "<p>Something here</p>",
                        "image": null,
                        "featured": 0,
                        "page": 0,
                        "status": "draft",
                        "language": "en_US",
                        "meta_title": null,
                        "meta_description": null,
                        "author_id": 1,
                        "created_at": 1424346793572,
                        "created_by": 1,
                        "updated_at": 1424346812457,
                        "updated_by": 1,
                        "published_at": null,
                        "published_by": null
                    }
                ],
                "users": [
                    {
                        "id": 1,
                        "uuid": "6a013e8f-24d3-4c77-901a-7e57f6537f47",
                        "name": "test test2",
                        "slug": "test",
                        "password": "some_password",
                        "email": "my_email",
                        "image": null,
                        "cover": null,
                        "bio": null,
                        "website": null,
                        "location": null,
                        "accessibility": null,
                        "status": "active",
                        "language": "en_US",
                        "meta_title": null,
                        "meta_description": null,
                        "last_login": 1424346712870,
                        "created_at": 1424346562473,
                        "created_by": 1,
                        "updated_at": 1424346712870,
                        "updated_by": 1
                    }
                ],
                "tags": [
                    {
                        "id": 1,
                        "uuid": "befcb6c7-c777-4a65-a272-6e2577cade61",
                        "name": "Getting Started",
                        "slug": "getting-started",
                        "description": null,
                        "image": null,
                        "hidden": 0,
                        "parent_id": null,
                        "meta_title": null,
                        "meta_description": null,
                        "created_at": 1424346554967,
                        "created_by": 1,
                        "updated_at": 1424346554967,
                        "updated_by": 1
                    }
                ],
                "posts_tags": [
                    {
                        "id": 1,
                        "post_id": 1,
                        "tag_id": 1
                    }
                ]
            }
        }
    ]
}

Given(/^a ghost backup file version (\d+) with some sample posts$/) do |version|
  fixture = File.join __dir__, '..', 'fixtures', "version-#{ version }.json"
  write_file 'GhostBackup.json', File.read(fixture)
end
require 'aruba/cucumber'
Feature: Import posts
  As a Ghost user that have a lot of posts written in the ghost plataform.
  In order to try Jekyll.
  I want to import the posts that I already written.

  Scenario: Import a simple backup file
    Given a file named "GhostBackup.json" with:
    """
    {
        "data": {
            "posts": [
                {
                    "title": "Welcome to Ghost",
                    "slug": "welcome-to-ghost",
                    "markdown": "You're live!",
                    "featured": 0,
                    "status": "published",
                    "published_at": "2014-02-21T01:14:57.000Z"
                }
            ]
        }
    }
    """
    When I run `jekyll_ghost_importer GhostBackup.json`
    Then a directory named "_posts" should exist
    Then the file "_posts/2014-02-21-welcome-to-ghost.markdown" should contain:
    """
    ---
    layout: post
    title: Welcome to Ghost
    date: '2014-02-21 01:14:57'
    ---

    You're live!
    """

  Scenario: Import a backup file with two posts.
    Given a file named "GhostBackup.json" with:
    """
    {
        "data": {
            "posts": [
                {
                    "id": 1,
                    "uuid": "1425c966-bff2-4e32-98f6-222b4a7059e5",
                    "title": "Welcome to Ghost",
                    "slug": "welcome-to-ghost",
                    "markdown": "You're live!",
                    "image": null,
                    "featured": 0,
                    "page": 0,
                    "status": "published",
                    "language": "en_US",
                    "meta_title": null,
                    "meta_description": null,
                    "author_id": 1,
                    "created_at": "2014-02-21T01:14:57.000Z",
                    "created_by": 1,
                    "updated_at": "2014-02-21T01:14:57.000Z",
                    "updated_by": 1,
                    "published_at": "2014-02-21T01:14:57.000Z",
                    "published_by": 1
                },
                {
                    "id": 2,
                    "uuid": "1d901d55-c286-427a-8b9b-16a7f37a8a8e",
                    "title": "Tengo otro blog",
                    "slug": "tengo-otro-blog",
                    "markdown": "Y con este ya son tres.",
                    "image": null,
                    "featured": 0,
                    "page": 0,
                    "status": "published",
                    "language": "en_US",
                    "meta_title": null,
                    "meta_description": null,
                    "author_id": 1,
                    "created_at": "2014-02-21T02:31:55.000Z",
                    "created_by": 1,
                    "updated_at": "2014-02-21T02:31:55.000Z",
                    "updated_by": 1,
                    "published_at": "2014-02-21T02:31:55.000Z",
                    "published_by": 1
                }
            ],
            "users": [
                {
                    "id": 1,
                    "uuid": "992a86cc-bca7-400e-affe-9df3fb17d27e",
                    "name": "eloyesp",
                    "slug": "eloy",
                    "password": "$2a$10$6saUGJvuZXHR3SAY5tSevumPoHmrmHzB9QRM3Zx.eugBcFqvlscva",
                    "email": "eloyesp@gmail.com",
                    "image": "//www.gravatar.com/avatar/224f5b1b5ee448ec8152236ede91908c?d=404",
                    "cover": null,
                    "bio": "",
                    "website": "eloyesp@gmail.com",
                    "location": "",
                    "accessibility": null,
                    "status": "active",
                    "language": "en_US",
                    "meta_title": null,
                    "meta_description": null,
                    "last_login": null,
                    "created_at": "2014-02-21T01:15:40.000Z",
                    "created_by": 1,
                    "updated_at": "2014-05-25T02:00:35.000Z",
                    "updated_by": 1
                }
            ]
        }
    }
    """
    When I run `jekyll_ghost_importer GhostBackup.json`
    Then the following files should exist:
      | _posts/2014-02-21-welcome-to-ghost.markdown |
      | _posts/2014-02-21-tengo-otro-blog.markdown  |

  Scenario: Import a backup file with drafts
    Given a file named "GhostBackup.json" with:
    """
    {
        "data": {
            "posts": [
                {
                    "id": 5,
                    "title": "Something Software",
                    "slug": "something-software",
                    "markdown": "Something here",
                    "image": null,
                    "featured": 0,
                    "page": 0,
                    "status": "draft",
                    "language": "en_US",
                    "meta_title": null,
                    "meta_description": null,
                    "author_id": 1,
                    "created_at": "2014-03-04T23:22:48.000Z",
                    "created_by": 1,
                    "updated_at": "2014-03-11T23:50:56.000Z",
                    "updated_by": 1,
                    "published_at": null,
                    "published_by": null
                }
            ]
        }
    }
    """
    When I run `jekyll_ghost_importer GhostBackup.json`
    Then a directory named "_drafts" should exist
    Then the file "_drafts/something-software.markdown" should contain:
    """
    Something here
    """

  Scenario: Import a backup file with the new format
    Given a file named "GhostBackup.json" with:
    """
    {
        "db": [
            {
                "data": {
                    "posts": [
                        {
                            "title": "Welcome to Ghost",
                            "slug": "welcome-to-ghost",
                            "markdown": "You're live!",
                            "featured": 0,
                            "status": "published",
                            "published_at": "2014-02-21T01:14:57.000Z"
                        }, {
                            "id": 2,
                            "uuid": "1d901d55-c286-427a-8b9b-16a7f37a8a8e",
                            "title": "Tengo otro blog",
                            "slug": "tengo-otro-blog",
                            "markdown": "Y con este ya son tres.",
                            "image": null,
                            "featured": 0,
                            "page": 0,
                            "status": "published",
                            "language": "en_US",
                            "meta_title": null,
                            "meta_description": null,
                            "author_id": 1,
                            "created_at": "2014-02-21T02:31:55.000Z",
                            "created_by": 1,
                            "updated_at": "2014-02-21T02:31:55.000Z",
                            "updated_by": 1,
                            "published_at": "2014-02-21T02:31:55.000Z",
                            "published_by": 1
                        }, {
                            "id": 5,
                            "title": "Something Software",
                            "slug": "something-software",
                            "markdown": "Something here",
                            "image": null,
                            "featured": 0,
                            "page": 0,
                            "status": "draft",
                            "language": "en_US",
                            "meta_title": null,
                            "meta_description": null,
                            "author_id": 1,
                            "created_at": "2014-03-04T23:22:48.000Z",
                            "created_by": 1,
                            "updated_at": "2014-03-11T23:50:56.000Z",
                            "updated_by": 1,
                            "published_at": null,
                            "published_by": null
                        }
                    ]
                }
            }
        ]
    }
    """
    When I run `jekyll_ghost_importer GhostBackup.json`
    Then a directory named "_posts" should exist
    And the following files should exist:
      | _posts/2014-02-21-welcome-to-ghost.markdown |
      | _posts/2014-02-21-tengo-otro-blog.markdown  |
    And the file "_posts/2014-02-21-welcome-to-ghost.markdown" should contain:
    """
    ---
    layout: post
    title: Welcome to Ghost
    date: '2014-02-21 01:14:57'
    ---

    You're live!
    """
    And a directory named "_drafts" should exist
    And the file "_drafts/something-software.markdown" should contain:
    """
    Something here
    """

  Scenario: Import a backup file with a new format
    Given a ghost backup file version 003 with some sample posts
    When I run `jekyll_ghost_importer GhostBackup.json`
    Then it should pass with:
    """
    3 posts imported ( 1 draft )
    """
    And a directory named "_posts" should exist
    And the following files should exist:
      | _posts/2015-02-19-welcome-to-ghost.markdown |
      | _posts/2015-02-19-new_post.markdown  |
    And the file "_posts/2015-02-19-welcome-to-ghost.markdown" should contain:
    """
    ---
    layout: post
    title: Welcome to Ghost
    date: '2015-02-19 11:49:14'
    tags:
    - getting-started
    ---

    You're live!
    """
    And a directory named "_drafts" should exist
    And the file "_drafts/test-draft.markdown" should contain:
    """
    Something here
    """

  Scenario: Import a draft with an invalid published_at date
    Given a file named "draft_with_invalid_date.json" with:
    """
    {
        "db": [
            {
                "meta": {
                    "exported_on": 1424346829618,
                    "version": "003"
                },
                "data": {
                "posts": [
                  {
                      "id": 824,
                      "uuid": "3f932273-14ef-4a7d-8119-25cfee021b0c",
                      "title": "Are you using a fixed width font for development?",
                      "slug": "temp-slug-9",
                      "markdown": "This is just a draft, so the date doesn't really matter",
                      "html": "<p>This is just a draft, so the date doesn't really matter</p>",
                      "image": null,
                      "featured": 0,
                      "page": 0,
                      "status": "draft",
                      "language": "en_US",
                      "meta_title": null,
                      "meta_description": null,
                      "author_id": 1,
                      "created_at": "2013-05-22T08:30:25.000Z",
                      "created_by": 1,
                      "updated_at": "2013-05-22T08:30:25.000Z",
                      "updated_by": 1,
                      "published_at": "0000-00-00 00:00:00",
                      "published_by": 1,
                      "visibility": "public",
                      "mobiledoc": null
                   }
                 ],
                 "users": [
                        {
                            "id": 1,
                            "uuid": "6a013e8f-24d3-4c77-901a-7e57f6537f47",
                            "name": "test test2",
                            "slug": "test",
                            "password": "some_password",
                            "email": "my_email",
                            "image": null,
                            "cover": null,
                            "bio": null,
                            "website": null,
                            "location": null,
                            "accessibility": null,
                            "status": "active",
                            "language": "en_US",
                            "meta_title": null,
                            "meta_description": null,
                            "last_login": 1424346712870,
                            "created_at": 1424346562473,
                            "created_by": 1,
                            "updated_at": 1424346712870,
                            "updated_by": 1
                        }
                    ],
                    "tags": [
                        {
                            "id": 1,
                            "uuid": "befcb6c7-c777-4a65-a272-6e2577cade61",
                            "name": "Getting Started",
                            "slug": "getting-started",
                            "description": null,
                            "image": null,
                            "hidden": 0,
                            "parent_id": null,
                            "meta_title": null,
                            "meta_description": null,
                            "created_at": 1424346554967,
                            "created_by": 1,
                            "updated_at": 1424346554967,
                            "updated_by": 1
                        }
                    ],
                    "posts_tags": [
                        {
                            "id": 1,
                            "post_id": 1,
                            "tag_id": 1
                        }
                    ]
                }
            }
        ]
    }
    """
    When I run `jekyll_ghost_importer draft_with_invalid_date.json`
    Then it should pass with:
    """
    1 posts imported ( 1 draft )
    """
    And a directory named "_drafts" should exist
    And the file "_drafts/temp-slug-9.markdown" should contain:
    """
    ---
    layout: post
    title: Are you using a fixed width font for development?
    ---
    
    This is just a draft, so the date doesn't really matter
    """
module JekyllGhostImporter
end
/.bundle/
/.yardoc
/Gemfile.lock
/_yardoc/
/coverage/
/doc/
/pkg/
/spec/reports/
/tmp/
*.bundle
*.so
*.o
*.a
mkmf.log
                    GNU GENERAL PUBLIC LICENSE
                       Version 3, 29 June 2007

 Copyright (C) 2007 Free Software Foundation, Inc. <http://fsf.org/>
 Everyone is permitted to copy and distribute verbatim copies
 of this license document, but changing it is not allowed.

                            Preamble

  The GNU General Public License is a free, copyleft license for
software and other kinds of works.

  The licenses for most software and other practical works are designed
to take away your freedom to share and change the works.  By contrast,
the GNU General Public License is intended to guarantee your freedom to
share and change all versions of a program--to make sure it remains free
software for all its users.  We, the Free Software Foundation, use the
GNU General Public License for most of our software; it applies also to
any other work released this way by its authors.  You can apply it to
your programs, too.

  When we speak of free software, we are referring to freedom, not
price.  Our General Public Licenses are designed to make sure that you
have the freedom to distribute copies of free software (and charge for
them if you wish), that you receive source code or can get it if you
want it, that you can change the software or use pieces of it in new
free programs, and that you know you can do these things.

  To protect your rights, we need to prevent others from denying you
these rights or asking you to surrender the rights.  Therefore, you have
certain responsibilities if you distribute copies of the software, or if
you modify it: responsibilities to respect the freedom of others.

  For example, if you distribute copies of such a program, whether
gratis or for a fee, you must pass on to the recipients the same
freedoms that you received.  You must make sure that they, too, receive
or can get the source code.  And you must show them these terms so they
know their rights.

  Developers that use the GNU GPL protect your rights with two steps:
(1) assert copyright on the software, and (2) offer you this License
giving you legal permission to copy, distribute and/or modify it.

  For the developers' and authors' protection, the GPL clearly explains
that there is no warranty for this free software.  For both users' and
authors' sake, the GPL requires that modified versions be marked as
changed, so that their problems will not be attributed erroneously to
authors of previous versions.

  Some devices are designed to deny users access to install or run
modified versions of the software inside them, although the manufacturer
can do so.  This is fundamentally incompatible with the aim of
protecting users' freedom to change the software.  The systematic
pattern of such abuse occurs in the area of products for individuals to
use, which is precisely where it is most unacceptable.  Therefore, we
have designed this version of the GPL to prohibit the practice for those
products.  If such problems arise substantially in other domains, we
stand ready to extend this provision to those domains in future versions
of the GPL, as needed to protect the freedom of users.

  Finally, every program is threatened constantly by software patents.
States should not allow patents to restrict development and use of
software on general-purpose computers, but in those that do, we wish to
avoid the special danger that patents applied to a free program could
make it effectively proprietary.  To prevent this, the GPL assures that
patents cannot be used to render the program non-free.

  The precise terms and conditions for copying, distribution and
modification follow.

                       TERMS AND CONDITIONS

  0. Definitions.

  "This License" refers to version 3 of the GNU General Public License.

  "Copyright" also means copyright-like laws that apply to other kinds of
works, such as semiconductor masks.

  "The Program" refers to any copyrightable work licensed under this
License.  Each licensee is addressed as "you".  "Licensees" and
"recipients" may be individuals or organizations.

  To "modify" a work means to copy from or adapt all or part of the work
in a fashion requiring copyright permission, other than the making of an
exact copy.  The resulting work is called a "modified version" of the
earlier work or a work "based on" the earlier work.

  A "covered work" means either the unmodified Program or a work based
on the Program.

  To "propagate" a work means to do anything with it that, without
permission, would make you directly or secondarily liable for
infringement under applicable copyright law, except executing it on a
computer or modifying a private copy.  Propagation includes copying,
distribution (with or without modification), making available to the
public, and in some countries other activities as well.

  To "convey" a work means any kind of propagation that enables other
parties to make or receive copies.  Mere interaction with a user through
a computer network, with no transfer of a copy, is not conveying.

  An interactive user interface displays "Appropriate Legal Notices"
to the extent that it includes a convenient and prominently visible
feature that (1) displays an appropriate copyright notice, and (2)
tells the user that there is no warranty for the work (except to the
extent that warranties are provided), that licensees may convey the
work under this License, and how to view a copy of this License.  If
the interface presents a list of user commands or options, such as a
menu, a prominent item in the list meets this criterion.

  1. Source Code.

  The "source code" for a work means the preferred form of the work
for making modifications to it.  "Object code" means any non-source
form of a work.

  A "Standard Interface" means an interface that either is an official
standard defined by a recognized standards body, or, in the case of
interfaces specified for a particular programming language, one that
is widely used among developers working in that language.

  The "System Libraries" of an executable work include anything, other
than the work as a whole, that (a) is included in the normal form of
packaging a Major Component, but which is not part of that Major
Component, and (b) serves only to enable use of the work with that
Major Component, or to implement a Standard Interface for which an
implementation is available to the public in source code form.  A
"Major Component", in this context, means a major essential component
(kernel, window system, and so on) of the specific operating system
(if any) on which the executable work runs, or a compiler used to
produce the work, or an object code interpreter used to run it.

  The "Corresponding Source" for a work in object code form means all
the source code needed to generate, install, and (for an executable
work) run the object code and to modify the work, including scripts to
control those activities.  However, it does not include the work's
System Libraries, or general-purpose tools or generally available free
programs which are used unmodified in performing those activities but
which are not part of the work.  For example, Corresponding Source
includes interface definition files associated with source files for
the work, and the source code for shared libraries and dynamically
linked subprograms that the work is specifically designed to require,
such as by intimate data communication or control flow between those
subprograms and other parts of the work.

  The Corresponding Source need not include anything that users
can regenerate automatically from other parts of the Corresponding
Source.

  The Corresponding Source for a work in source code form is that
same work.

  2. Basic Permissions.

  All rights granted under this License are granted for the term of
copyright on the Program, and are irrevocable provided the stated
conditions are met.  This License explicitly affirms your unlimited
permission to run the unmodified Program.  The output from running a
covered work is covered by this License only if the output, given its
content, constitutes a covered work.  This License acknowledges your
rights of fair use or other equivalent, as provided by copyright law.

  You may make, run and propagate covered works that you do not
convey, without conditions so long as your license otherwise remains
in force.  You may convey covered works to others for the sole purpose
of having them make modifications exclusively for you, or provide you
with facilities for running those works, provided that you comply with
the terms of this License in conveying all material for which you do
not control copyright.  Those thus making or running the covered works
for you must do so exclusively on your behalf, under your direction
and control, on terms that prohibit them from making any copies of
your copyrighted material outside their relationship with you.

  Conveying under any other circumstances is permitted solely under
the conditions stated below.  Sublicensing is not allowed; section 10
makes it unnecessary.

  3. Protecting Users' Legal Rights From Anti-Circumvention Law.

  No covered work shall be deemed part of an effective technological
measure under any applicable law fulfilling obligations under article
11 of the WIPO copyright treaty adopted on 20 December 1996, or
similar laws prohibiting or restricting circumvention of such
measures.

  When you convey a covered work, you waive any legal power to forbid
circumvention of technological measures to the extent such circumvention
is effected by exercising rights under this License with respect to
the covered work, and you disclaim any intention to limit operation or
modification of the work as a means of enforcing, against the work's
users, your or third parties' legal rights to forbid circumvention of
technological measures.

  4. Conveying Verbatim Copies.

  You may convey verbatim copies of the Program's source code as you
receive it, in any medium, provided that you conspicuously and
appropriately publish on each copy an appropriate copyright notice;
keep intact all notices stating that this License and any
non-permissive terms added in accord with section 7 apply to the code;
keep intact all notices of the absence of any warranty; and give all
recipients a copy of this License along with the Program.

  You may charge any price or no price for each copy that you convey,
and you may offer support or warranty protection for a fee.

  5. Conveying Modified Source Versions.

  You may convey a work based on the Program, or the modifications to
produce it from the Program, in the form of source code under the
terms of section 4, provided that you also meet all of these conditions:

    a) The work must carry prominent notices stating that you modified
    it, and giving a relevant date.

    b) The work must carry prominent notices stating that it is
    released under this License and any conditions added under section
    7.  This requirement modifies the requirement in section 4 to
    "keep intact all notices".

    c) You must license the entire work, as a whole, under this
    License to anyone who comes into possession of a copy.  This
    License will therefore apply, along with any applicable section 7
    additional terms, to the whole of the work, and all its parts,
    regardless of how they are packaged.  This License gives no
    permission to license the work in any other way, but it does not
    invalidate such permission if you have separately received it.

    d) If the work has interactive user interfaces, each must display
    Appropriate Legal Notices; however, if the Program has interactive
    interfaces that do not display Appropriate Legal Notices, your
    work need not make them do so.

  A compilation of a covered work with other separate and independent
works, which are not by their nature extensions of the covered work,
and which are not combined with it such as to form a larger program,
in or on a volume of a storage or distribution medium, is called an
"aggregate" if the compilation and its resulting copyright are not
used to limit the access or legal rights of the compilation's users
beyond what the individual works permit.  Inclusion of a covered work
in an aggregate does not cause this License to apply to the other
parts of the aggregate.

  6. Conveying Non-Source Forms.

  You may convey a covered work in object code form under the terms
of sections 4 and 5, provided that you also convey the
machine-readable Corresponding Source under the terms of this License,
in one of these ways:

    a) Convey the object code in, or embodied in, a physical product
    (including a physical distribution medium), accompanied by the
    Corresponding Source fixed on a durable physical medium
    customarily used for software interchange.

    b) Convey the object code in, or embodied in, a physical product
    (including a physical distribution medium), accompanied by a
    written offer, valid for at least three years and valid for as
    long as you offer spare parts or customer support for that product
    model, to give anyone who possesses the object code either (1) a
    copy of the Corresponding Source for all the software in the
    product that is covered by this License, on a durable physical
    medium customarily used for software interchange, for a price no
    more than your reasonable cost of physically performing this
    conveying of source, or (2) access to copy the
    Corresponding Source from a network server at no charge.

    c) Convey individual copies of the object code with a copy of the
    written offer to provide the Corresponding Source.  This
    alternative is allowed only occasionally and noncommercially, and
    only if you received the object code with such an offer, in accord
    with subsection 6b.

    d) Convey the object code by offering access from a designated
    place (gratis or for a charge), and offer equivalent access to the
    Corresponding Source in the same way through the same place at no
    further charge.  You need not require recipients to copy the
    Corresponding Source along with the object code.  If the place to
    copy the object code is a network server, the Corresponding Source
    may be on a different server (operated by you or a third party)
    that supports equivalent copying facilities, provided you maintain
    clear directions next to the object code saying where to find the
    Corresponding Source.  Regardless of what server hosts the
    Corresponding Source, you remain obligated to ensure that it is
    available for as long as needed to satisfy these requirements.

    e) Convey the object code using peer-to-peer transmission, provided
    you inform other peers where the object code and Corresponding
    Source of the work are being offered to the general public at no
    charge under subsection 6d.

  A separable portion of the object code, whose source code is excluded
from the Corresponding Source as a System Library, need not be
included in conveying the object code work.

  A "User Product" is either (1) a "consumer product", which means any
tangible personal property which is normally used for personal, family,
or household purposes, or (2) anything designed or sold for incorporation
into a dwelling.  In determining whether a product is a consumer product,
doubtful cases shall be resolved in favor of coverage.  For a particular
product received by a particular user, "normally used" refers to a
typical or common use of that class of product, regardless of the status
of the particular user or of the way in which the particular user
actually uses, or expects or is expected to use, the product.  A product
is a consumer product regardless of whether the product has substantial
commercial, industrial or non-consumer uses, unless such uses represent
the only significant mode of use of the product.

  "Installation Information" for a User Product means any methods,
procedures, authorization keys, or other information required to install
and execute modified versions of a covered work in that User Product from
a modified version of its Corresponding Source.  The information must
suffice to ensure that the continued functioning of the modified object
code is in no case prevented or interfered with solely because
modification has been made.

  If you convey an object code work under this section in, or with, or
specifically for use in, a User Product, and the conveying occurs as
part of a transaction in which the right of possession and use of the
User Product is transferred to the recipient in perpetuity or for a
fixed term (regardless of how the transaction is characterized), the
Corresponding Source conveyed under this section must be accompanied
by the Installation Information.  But this requirement does not apply
if neither you nor any third party retains the ability to install
modified object code on the User Product (for example, the work has
been installed in ROM).

  The requirement to provide Installation Information does not include a
requirement to continue to provide support service, warranty, or updates
for a work that has been modified or installed by the recipient, or for
the User Product in which it has been modified or installed.  Access to a
network may be denied when the modification itself materially and
adversely affects the operation of the network or violates the rules and
protocols for communication across the network.

  Corresponding Source conveyed, and Installation Information provided,
in accord with this section must be in a format that is publicly
documented (and with an implementation available to the public in
source code form), and must require no special password or key for
unpacking, reading or copying.

  7. Additional Terms.

  "Additional permissions" are terms that supplement the terms of this
License by making exceptions from one or more of its conditions.
Additional permissions that are applicable to the entire Program shall
be treated as though they were included in this License, to the extent
that they are valid under applicable law.  If additional permissions
apply only to part of the Program, that part may be used separately
under those permissions, but the entire Program remains governed by
this License without regard to the additional permissions.

  When you convey a copy of a covered work, you may at your option
remove any additional permissions from that copy, or from any part of
it.  (Additional permissions may be written to require their own
removal in certain cases when you modify the work.)  You may place
additional permissions on material, added by you to a covered work,
for which you have or can give appropriate copyright permission.

  Notwithstanding any other provision of this License, for material you
add to a covered work, you may (if authorized by the copyright holders of
that material) supplement the terms of this License with terms:

    a) Disclaiming warranty or limiting liability differently from the
    terms of sections 15 and 16 of this License; or

    b) Requiring preservation of specified reasonable legal notices or
    author attributions in that material or in the Appropriate Legal
    Notices displayed by works containing it; or

    c) Prohibiting misrepresentation of the origin of that material, or
    requiring that modified versions of such material be marked in
    reasonable ways as different from the original version; or

    d) Limiting the use for publicity purposes of names of licensors or
    authors of the material; or

    e) Declining to grant rights under trademark law for use of some
    trade names, trademarks, or service marks; or

    f) Requiring indemnification of licensors and authors of that
    material by anyone who conveys the material (or modified versions of
    it) with contractual assumptions of liability to the recipient, for
    any liability that these contractual assumptions directly impose on
    those licensors and authors.

  All other non-permissive additional terms are considered "further
restrictions" within the meaning of section 10.  If the Program as you
received it, or any part of it, contains a notice stating that it is
governed by this License along with a term that is a further
restriction, you may remove that term.  If a license document contains
a further restriction but permits relicensing or conveying under this
License, you may add to a covered work material governed by the terms
of that license document, provided that the further restriction does
not survive such relicensing or conveying.

  If you add terms to a covered work in accord with this section, you
must place, in the relevant source files, a statement of the
additional terms that apply to those files, or a notice indicating
where to find the applicable terms.

  Additional terms, permissive or non-permissive, may be stated in the
form of a separately written license, or stated as exceptions;
the above requirements apply either way.

  8. Termination.

  You may not propagate or modify a covered work except as expressly
provided under this License.  Any attempt otherwise to propagate or
modify it is void, and will automatically terminate your rights under
this License (including any patent licenses granted under the third
paragraph of section 11).

  However, if you cease all violation of this License, then your
license from a particular copyright holder is reinstated (a)
provisionally, unless and until the copyright holder explicitly and
finally terminates your license, and (b) permanently, if the copyright
holder fails to notify you of the violation by some reasonable means
prior to 60 days after the cessation.

  Moreover, your license from a particular copyright holder is
reinstated permanently if the copyright holder notifies you of the
violation by some reasonable means, this is the first time you have
received notice of violation of this License (for any work) from that
copyright holder, and you cure the violation prior to 30 days after
your receipt of the notice.

  Termination of your rights under this section does not terminate the
licenses of parties who have received copies or rights from you under
this License.  If your rights have been terminated and not permanently
reinstated, you do not qualify to receive new licenses for the same
material under section 10.

  9. Acceptance Not Required for Having Copies.

  You are not required to accept this License in order to receive or
run a copy of the Program.  Ancillary propagation of a covered work
occurring solely as a consequence of using peer-to-peer transmission
to receive a copy likewise does not require acceptance.  However,
nothing other than this License grants you permission to propagate or
modify any covered work.  These actions infringe copyright if you do
not accept this License.  Therefore, by modifying or propagating a
covered work, you indicate your acceptance of this License to do so.

  10. Automatic Licensing of Downstream Recipients.

  Each time you convey a covered work, the recipient automatically
receives a license from the original licensors, to run, modify and
propagate that work, subject to this License.  You are not responsible
for enforcing compliance by third parties with this License.

  An "entity transaction" is a transaction transferring control of an
organization, or substantially all assets of one, or subdividing an
organization, or merging organizations.  If propagation of a covered
work results from an entity transaction, each party to that
transaction who receives a copy of the work also receives whatever
licenses to the work the party's predecessor in interest had or could
give under the previous paragraph, plus a right to possession of the
Corresponding Source of the work from the predecessor in interest, if
the predecessor has it or can get it with reasonable efforts.

  You may not impose any further restrictions on the exercise of the
rights granted or affirmed under this License.  For example, you may
not impose a license fee, royalty, or other charge for exercise of
rights granted under this License, and you may not initiate litigation
(including a cross-claim or counterclaim in a lawsuit) alleging that
any patent claim is infringed by making, using, selling, offering for
sale, or importing the Program or any portion of it.

  11. Patents.

  A "contributor" is a copyright holder who authorizes use under this
License of the Program or a work on which the Program is based.  The
work thus licensed is called the contributor's "contributor version".

  A contributor's "essential patent claims" are all patent claims
owned or controlled by the contributor, whether already acquired or
hereafter acquired, that would be infringed by some manner, permitted
by this License, of making, using, or selling its contributor version,
but do not include claims that would be infringed only as a
consequence of further modification of the contributor version.  For
purposes of this definition, "control" includes the right to grant
patent sublicenses in a manner consistent with the requirements of
this License.

  Each contributor grants you a non-exclusive, worldwide, royalty-free
patent license under the contributor's essential patent claims, to
make, use, sell, offer for sale, import and otherwise run, modify and
propagate the contents of its contributor version.

  In the following three paragraphs, a "patent license" is any express
agreement or commitment, however denominated, not to enforce a patent
(such as an express permission to practice a patent or covenant not to
sue for patent infringement).  To "grant" such a patent license to a
party means to make such an agreement or commitment not to enforce a
patent against the party.

  If you convey a covered work, knowingly relying on a patent license,
and the Corresponding Source of the work is not available for anyone
to copy, free of charge and under the terms of this License, through a
publicly available network server or other readily accessible means,
then you must either (1) cause the Corresponding Source to be so
available, or (2) arrange to deprive yourself of the benefit of the
patent license for this particular work, or (3) arrange, in a manner
consistent with the requirements of this License, to extend the patent
license to downstream recipients.  "Knowingly relying" means you have
actual knowledge that, but for the patent license, your conveying the
covered work in a country, or your recipient's use of the covered work
in a country, would infringe one or more identifiable patents in that
country that you have reason to believe are valid.

  If, pursuant to or in connection with a single transaction or
arrangement, you convey, or propagate by procuring conveyance of, a
covered work, and grant a patent license to some of the parties
receiving the covered work authorizing them to use, propagate, modify
or convey a specific copy of the covered work, then the patent license
you grant is automatically extended to all recipients of the covered
work and works based on it.

  A patent license is "discriminatory" if it does not include within
the scope of its coverage, prohibits the exercise of, or is
conditioned on the non-exercise of one or more of the rights that are
specifically granted under this License.  You may not convey a covered
work if you are a party to an arrangement with a third party that is
in the business of distributing software, under which you make payment
to the third party based on the extent of your activity of conveying
the work, and under which the third party grants, to any of the
parties who would receive the covered work from you, a discriminatory
patent license (a) in connection with copies of the covered work
conveyed by you (or copies made from those copies), or (b) primarily
for and in connection with specific products or compilations that
contain the covered work, unless you entered into that arrangement,
or that patent license was granted, prior to 28 March 2007.

  Nothing in this License shall be construed as excluding or limiting
any implied license or other defenses to infringement that may
otherwise be available to you under applicable patent law.

  12. No Surrender of Others' Freedom.

  If conditions are imposed on you (whether by court order, agreement or
otherwise) that contradict the conditions of this License, they do not
excuse you from the conditions of this License.  If you cannot convey a
covered work so as to satisfy simultaneously your obligations under this
License and any other pertinent obligations, then as a consequence you may
not convey it at all.  For example, if you agree to terms that obligate you
to collect a royalty for further conveying from those to whom you convey
the Program, the only way you could satisfy both those terms and this
License would be to refrain entirely from conveying the Program.

  13. Use with the GNU Affero General Public License.

  Notwithstanding any other provision of this License, you have
permission to link or combine any covered work with a work licensed
under version 3 of the GNU Affero General Public License into a single
combined work, and to convey the resulting work.  The terms of this
License will continue to apply to the part which is the covered work,
but the special requirements of the GNU Affero General Public License,
section 13, concerning interaction through a network will apply to the
combination as such.

  14. Revised Versions of this License.

  The Free Software Foundation may publish revised and/or new versions of
the GNU General Public License from time to time.  Such new versions will
be similar in spirit to the present version, but may differ in detail to
address new problems or concerns.

  Each version is given a distinguishing version number.  If the
Program specifies that a certain numbered version of the GNU General
Public License "or any later version" applies to it, you have the
option of following the terms and conditions either of that numbered
version or of any later version published by the Free Software
Foundation.  If the Program does not specify a version number of the
GNU General Public License, you may choose any version ever published
by the Free Software Foundation.

  If the Program specifies that a proxy can decide which future
versions of the GNU General Public License can be used, that proxy's
public statement of acceptance of a version permanently authorizes you
to choose that version for the Program.

  Later license versions may give you additional or different
permissions.  However, no additional obligations are imposed on any
author or copyright holder as a result of your choosing to follow a
later version.

  15. Disclaimer of Warranty.

  THERE IS NO WARRANTY FOR THE PROGRAM, TO THE EXTENT PERMITTED BY
APPLICABLE LAW.  EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT
HOLDERS AND/OR OTHER PARTIES PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY
OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO,
THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR
PURPOSE.  THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM
IS WITH YOU.  SHOULD THE PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF
ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

  16. Limitation of Liability.

  IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING
WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MODIFIES AND/OR CONVEYS
THE PROGRAM AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY
GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF THE
USE OR INABILITY TO USE THE PROGRAM (INCLUDING BUT NOT LIMITED TO LOSS OF
DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY YOU OR THIRD
PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER PROGRAMS),
EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE POSSIBILITY OF
SUCH DAMAGES.

  17. Interpretation of Sections 15 and 16.

  If the disclaimer of warranty and limitation of liability provided
above cannot be given local legal effect according to their terms,
reviewing courts shall apply local law that most closely approximates
an absolute waiver of all civil liability in connection with the
Program, unless a warranty or assumption of liability accompanies a
copy of the Program in return for a fee.

                     END OF TERMS AND CONDITIONS

            How to Apply These Terms to Your New Programs

  If you develop a new program, and you want it to be of the greatest
possible use to the public, the best way to achieve this is to make it
free software which everyone can redistribute and change under these terms.

  To do so, attach the following notices to the program.  It is safest
to attach them to the start of each source file to most effectively
state the exclusion of warranty; and each file should have at least
the "copyright" line and a pointer to where the full notice is found.

    <one line to give the program's name and a brief idea of what it does.>
    Copyright (C) <year>  <name of author>

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.

Also add information on how to contact you by electronic and paper mail.

  If the program does terminal interaction, make it output a short
notice like this when it starts in an interactive mode:

    <program>  Copyright (C) <year>  <name of author>
    This program comes with ABSOLUTELY NO WARRANTY; for details type `show w'.
    This is free software, and you are welcome to redistribute it
    under certain conditions; type `show c' for details.

The hypothetical commands `show w' and `show c' should show the appropriate
parts of the General Public License.  Of course, your program's commands
might be different; for a GUI interface, you would use an "about box".

  You should also get your employer (if you work as a programmer) or school,
if any, to sign a "copyright disclaimer" for the program, if necessary.
For more information on this, and how to apply and follow the GNU GPL, see
<http://www.gnu.org/licenses/>.

  The GNU General Public License does not permit incorporating your program
into proprietary programs.  If your program is a subroutine library, you
may consider it more useful to permit linking proprietary applications with
the library.  If this is what you want to do, use the GNU Lesser General
Public License instead of this License.  But first, please read
<http://www.gnu.org/philosophy/why-not-lgpl.html>.
source 'https://rubygems.org'

# Specify your gem's dependencies in jekyll_ghost_importer.gemspec
gemspec
# A sample Guardfile
# More info at https://github.com/guard/guard#readme

guard 'cucumber', bundler: false do
  watch(%r{^features/.+\.feature$})
  watch(%r{^features/support/.+$})              { 'features' }
  watch(%r{^bin/.+$})                           { 'features' }
  watch(%r{^features/step_definitions/.+\.rb$}) { 'features' }
end
# coding: utf-8
Gem::Specification.new do |spec|
  spec.name          = "jekyll_ghost_importer"
  spec.version       = "0.4.0"
  spec.authors       = ["Eloy Espinaco"]
  spec.email         = ["eloyesp@gmail.com"]
  spec.summary       = %q{Import your posts from a ghost backup file.}
  spec.homepage      = ""
  spec.license       = "GPL-3.0+"

  spec.files         = `git ls-files -z`.split("\x0")
  spec.executables   = spec.files.grep(%r{^bin/}) { |f| File.basename(f) }
  spec.test_files    = spec.files.grep(%r{^(test|spec|features)/})
  spec.require_paths = ["lib"]

  spec.add_development_dependency "cucumber", '~> 1.3'
  spec.add_development_dependency "aruba",    '~> 0'
end
require "bundler/gem_tasks"
require 'cucumber/rake/task'

Cucumber::Rake::Task.new

task :default => :cucumber
[![Code Climate](http://img.shields.io/codeclimate/github/eloyesp/jekyll_ghost_importer.svg?maxAge=1800)](https://codeclimate.com/github/eloyesp/jekyll_ghost_importer)
[![Build status](https://img.shields.io/codeship/cb44c190-0061-0134-02b6-3a1fbd2b2974/master.svg?maxAge=1800)](https://codeship.com/projects/153176)
[![Gem Version](http://img.shields.io/gem/v/jekyll_ghost_importer.svg?maxAge=2592000)](https://rubygems.org/gems/jekyll_ghost_importer)

# Jekyll ghost importer

This program let you import your post on [ghost][1] to [jekyll][2]. It uses a
[ghost backup][3] to read the data and creates posts and drafts from them.

 [1]: https://ghost.org/about/
 [2]: http://jekyllrb.com/
 [3]: http://support.ghost.org/import-and-export-my-ghost-blog-settings-and-data/

## Installation

    $ gem install jekyll_ghost_importer

## Usage

Make a backup of your posts. Copy the file to the folder where you have your
jekyll blog, run:

    $ jekyll_ghost_importer GhostBackup.json

This will create the `_posts` folder and create there a file for each post in
the backup and will create a `_drafts` folder for yours drafts.

## Thanks

- To Fahri Cihan Demirci ([@femnad](https://github.com/femnad)) for
  adding support for the new backup format.

## Contributing

1. Fork it ( https://github.com/eloyesp/jekyll-ghost-importer/fork )
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create a new Pull Request

## License

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <http://www.gnu.org/licenses/>.

If you need to use this under different terms please write me directly.
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch",
            "type": "node",
            "request": "launch",
            "program": "${workspaceRoot}/botframework_bot.js",
            "stopOnEntry": false,
            "args": [],
            "cwd": "${workspaceRoot}",
            "preLaunchTask": null,
            "runtimeExecutable": null,
            "runtimeArgs": [
                "--nolazy"
            ],
            "env": {
                "NODE_ENV": "development"
            },
            "console": "internalConsole",
            "sourceMaps": false,
            "outDir": null
        },
        {
            "name": "Attach",
            "type": "node",
            "request": "attach",
            "port": 5858,
            "address": "localhost",
            "restart": false,
            "sourceMaps": false,
            "outDir": null,
            "localRoot": "${workspaceRoot}",
            "remoteRoot": null
        },
        {
            "name": "Attach to Process",
            "type": "node",
            "request": "attach",
            "processId": "${command.PickProcess}",
            "port": 5858,
            "sourceMaps": false,
            "outDir": null
        }
    ]
}