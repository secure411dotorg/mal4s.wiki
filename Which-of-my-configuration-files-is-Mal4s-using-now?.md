---

###Automatic selection of configuration files

`dissect.conf` is automatically read from the current working directory unless `--load-config PATH2CONFIG` is specified at the command line.  The [text] section of this file is used only when no text config is loaded.

Text config files (only the [text] section is used from this file) are matched to the file name by default.  For example, `mal4s --text-config-dir /opt/mal4s/data/ /opt/mal4s/data/sample--newns.mal4s` will search for `newns.conf` in three directories in this order: working directory, text-config-dir (/opt/mal4s/data/ in this example), and the share directory.  The share directory is defined internally at compile time, and may be different depending on installation.  On Mac using homebrew, this location is `/usr/local/Cellar/mal4s/version/share/mal4s/` and on Ubuntu it is `/usr/local/share/mal4s/`.

`--load-text-config PATH2CONFIG` bypasses the search paths and attempts to load the configuration only from the path specified.  This is required when using STDIN for the input data as the file name can not read from STDIN.

###Built in defaults

NOTE: Temporarily using the section of the source code with the defaults.  I will clear this up with command line/config options shortly.

####Text defaults
    //hoverUnsetField is the field replacement in hover lines where a non-existent field is addressed.
    //blank fields are not "empty", this would be considered a replacement for unset and not blank.
    hoverUnsetField = "";
    keyFormat = "${n1}";
    keyWidth = 90.0f;
    show_key = true;
    hide_date = false;

####[gource] defaults (main section)
    path = "-";
    default_path = true;

    ffp = false;

    hide_users = false;
    hide_tree = false;
    hide_files = false;
    hide_usernames = false;
    hide_filenames = true;
    hide_dirnames = true;
    hide_progress = true;
    hide_bloom = false;
    hide_mouse = false;
    hide_root = false;

    disable_exec = false;
    disable_browser = false;

    start_timestamp = 0;
    start_position = 0.0f;
    stop_position = 0.0f;
    stop_at_time = -1.0f;
    stop_on_idle = false;
    screenshot_at_end = false;
    stop_at_end = false;
    dont_stop = false;


    disable_auto_rotate = false;

    auto_skip_seconds = 1.0f;
    days_per_second = 0.1f; // TODO: check this is right
    file_idle_time = 0.0f;
    time_scale = 1.0f;

    loop = false;

    logo = "";
    logo_offset = vec2(20.0f,20.0f);

    colour_user_images = false;
    default_user_image = "";
    user_image_dir = "";
    user_image_map.clear();

    camera_zoom_min = 50.0f;
    camera_zoom_default = 100.0f;
    camera_zoom_max = 10000.0f;

    camera_mode = "overview";
    padding = 1.1f;

    crop_vertical = false;
    crop_horizontal = false;

    bloom_multiplier = 1.0f;
    bloom_intensity = 0.025f;

    background_colour = vec3(0.1f, 0.1f, 0.1f);
    background_image = texturemanager.getDir() + "dissectcyber.png";

    title = "";

    font_size = 16;
    dir_colour = vec3(1.0f);
    font_colour = vec3(1.0f);
    highlight_colour = vec3(1.0f);
    selection_colour = vec3(1.0, 1.0, 0.3f);

    elasticity = 0.0f;

    git_branch = "";

    log_format = "mal4s";
    date_format = "";

    max_files = 0;
    max_user_speed = 500.0f;
    max_file_lag = 5.0f;

    user_idle_time = 3.0f;
    user_friction = 1.0f;
    user_scale = 1.0f;

    follow_users.clear();
    highlight_users.clear();
    highlight_all_users = false;
    highlight_dirs = false;

    caption_file = "";
    caption_duration = 10.0f;
    caption_size = 16;
    caption_offset = 0;
    caption_colour = vec3(1.0f, 1.0f, 1.0f);

    gStringHashSeed = 31;

    //delete file filters
    for(std::vector<Regex*>::iterator it = file_filters.begin(); it != file_filters.end(); it++) {
        delete (*it);
    }
    file_filters.clear();
    file_extensions = false;

    //delete user filters
    for(std::vector<Regex*>::iterator it = user_filters.begin(); it != user_filters.end(); it++) {
        delete (*it);
    }
    user_filters.clear();

####[display] defaults