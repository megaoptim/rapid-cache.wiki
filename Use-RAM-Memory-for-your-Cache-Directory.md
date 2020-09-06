So you took the plunge and decided to get a dedicated server or VPS that has plenty of RAM (memory). Good for you! In this article I'll show you how to let Rapid Cache & WordPress access some of that extra memory. You can use it to improve performance and make WordPress even faster!

_**Intended Audience:** This article is aimed primarily at site owners who are running their own server and who are comfortable with the command line. The instructions provided in this article require at least some familiarity with Linux. If you don't have the skills to complete these tasks yourself, you might consider showing this article to your hosting company and request their assistance._

## Prerequisites

- Linux: A dedicated server. Or, a VPS with root access.
- You'll need some time to read over this article, plus 10 minutes to set things up.
- You'll need to have SSH access to your server and be somewhat comfortable at the command line.
  - Or, you'll need to show this article to your hosting company and request their assistance.

## Is RAM going to make a huge difference?

The answer is almost certainly yes.

- If you're on shared hosting, a dedicated server, or a VPS; and your server has an optical drive (quite common), you're going to benefit greatly from the details provided in this article.

- If your server runs an SSD (solid-state drive; aka: flash drive, digital drive), you will benefit slightly less, but it's still (definitely) worth your time to read over this article and make a decision that you feel good about. Remember, nothing is faster than RAM. Not even an SSD.

- _If your server doesn't have much RAM, no. You need a server that has enough extra RAM to hold your entire site (the cached version) in memory. How much RAM exactly? We suggest no less than 128MB, but this will depend entirely on the overall size of your site; e.g., how many Posts/Pages you have. If you have only a few, a measly 5MB could do just fine :-)_

## How will RAM make Rapid Cache even faster?

It will remove disk I/O (i.e., writes/reads) from the caching equation altogether. Thus, it can dramatically improve the amount of time that it takes Rapid Cache to do its thing. Keep in mind that Rapid Cache is already very fast, and it's certainly _much_ faster than WordPress with all of your plugins. However, if there is something more (and easy) that you can do to make cache reads/writes more efficient, you should. This can go a long way toward improving performance and the health of your server.

See: **Dashboard → Rapid Cache → Cache Directory**

![Cache Directory](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-1.png)

### Understanding Disk I/O (Input/Output = Writes/Reads)

The first time each page of your site is viewed by a visitor, what appears in the browser is cached; i.e., a file is written to the cache directory that you've told Rapid Cache to use. By default, Rapid Cache stores your cache files in a traditional file system. So there is disk input. Cache files are written in this phase.

_To see for yourself, log in to your site via FTP and navigate to: `/wp-content/cache/rapid-cache`. You will find many cache files in this directory. This is where Rapid Cache stores the work that WordPr``__``ess, your theme, and each of your plugins have already done._

Once a page is cached, when a new visitor comes along, and a previously cached file can be served, it is! This saves your server from performing additional DB queries, processing many thousands of lines of code behind-the-scenes, and it avoids the loading of themes/plugins too. The page is already cached. Rapid Cache just serves that back out. Easy peasy. Whenever this occurs, Rapid Cache simply reads from your configured cache directory and spits the content out in a browser. Thus, a lot of disk output occurs during this reading phase.

**If your site has a lot of traffic, there will be a _lot_ of disk I/O.** In particular, there will be a very large number of disk reads taking place. At least one file is read from disk each time a pageview occurs. That's not necessarily a bad thing. It's much more efficient than MySQL connections and/or regenerating the full content all over again. In other words, we don't want WordPress and your plugins to cycle through the exact same set of subroutines on each and every pageview. So disk I/O is much better than that terrible alternative. However, there is still room for improvement :-)

### RAM Improves Performance

Now that you understand what disk I/O is, you can understand that, ideally, Rapid Cache would like to avoid it. RAM to the rescue. If you have enough RAM, you can store the entire site (cached version) in memory, so that disk I/O is completely out of the picture.

---

## Put RAM to good use

I will walk through the steps needed to eliminate all disk I/O associated with Rapid Cache. The objective? To convert the cache directory that you've told Rapid Cache to use, into RAM; i.e., to tell your server to use RAM for that directory, instead of reading/writing to the hard drive.

_**Tip (Have a Backup Plan):** Before you do any sort of maintenance and/or fiddle with your server at the command line, a full backup is highly recommended. Please take a moment before you begin to backup your entire WordPress site, including the database. It's always a good idea._

---

### Step 1: A quick review of `/dev/shm` for Linux

`/dev/shm`, available in most Linux distros, is used to improve the performance of application software. Generally speaking, IO-intensive tasks that benefit from fast, No-HDD-read/write-space; such as video encoding, gaming, and page caching in WordPress. All of these can benefit from `/dev/shm`.

Log into your server via SSH and type:

```bash
$ df -h /dev/shm # Show stats for this device.
```

![Quick view to /dev/shm](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-2.png)

_This shows the total amount of shared memory that my server has in `/dev/shm`: `970M`. By default, many Linux distros set this to exactly 50% of the total RAM available. I am currently using `0%` of this RAM._

_**Note:** `/dev/shm` is also known as `tmpfs`. You can [learn more about it here](https://wiki.archlinux.org/index.php/Tmpfs). In the next steps, we are going to create a new `tmpfs` partition that is specifically for Rapid Cache._

---

### Step 2: Determine Absolute Path to Base Cache Directory

See: **Dashboard → Rapid Cache → Cache Directory**

This is the base directory for Rapid Cache. Inside this directory, Rapid Cache will create a few special sub-directories and store all of the work that WordPress, your theme, and plugins have already done. So this parent folder (full absolute path) is what Rapid Cache uses to store all cache types.

My base cache directory for Rapid Cache is:
`/var/www/website/wp-content/cache/rapid-cache`

![2015-09-07_23-24-51](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-1.png)

---

### Step 3: Disable Rapid Cache Temporarily

![2015-09-08_00-28-47](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-3.png)

---

### Step 4: Partition Shared Memory (`tmpfs`) for Rapid Cache

From the command line, log in to your server via SSH; e.g., `$ ssh mysite.com`. Once you're logged into your remote server, run the following commands to complete this step. Be sure to press "Enter" after you type each command; i.e., at the end of each line that is terminated by a `;` semicolon.

#### Gain root privileges.

```bash
$ sudo -i
```

#### Define **your** base Rapid Cache directory.

_Be sure to change this to the base directory for your site._

See: **Dashboard → Rapid Cache → Cache Directory**

```bash
$ rapidcache_base_dir="/var/www/website/wp-content/cache/rapid-cache";
# NOTE: This is just a temporary variable. It will die once you exit SSH.
# Temporary, because we only need it for the purpose of completing this step.
```

#### Define the `/cache` sub-directory.

This is the same for all sites. Rapid Cache stores the page cache in a `/cache` sub-directory. This step is necessary, because we only want to deal with the page cache—nothing else. For instance, the HTML Compressor cache should not be stored in RAM.

```bash
$ rapidcache_cache_dir="$rapidcache_base_dir"/cache;
# NOTE: This is just a temporary variable. It will die once you exit SSH.
# Temporary, because we only need it for the purpose of completing this step.
```

#### Wipe the cache; i.e., remove directory.

```bash
$ rm -rf "$rapidcache_cache_dir"
```

#### Recreate the cache directory to start fresh.

```bash
$ mkdir -p "$rapidcache_cache_dir"
```

#### Configure RAM-based `tmpfs` partition.

```bash
$ echo "tmpfs $rapidcache_cache_dir tmpfs defaults,size=128M 0 0" >> /etc/fstab
```

↑ The above creates a new line in your `/etc/fstab` file. Be sure to change **128M** to the number of megabytes that you want to give Rapid Cache. Before you decide how much to allocate, it's a good idea to estimate the total RAM that your site needs, plus a little extra just in case.

You can get a rough estimate by multiplying the total number of Posts/Pages that you have by 0.5. That's being very generous, by assuming that each Post/Page on your site is something like 512kbs in total HTML markup size. Remember, each category/tag/archive view may consume additional RAM. That's why it's important to be generous here. You don't want Rapid Cache to run out of RAM.

e.g., `200` posts/pages * `0.5` = **100MB**

_**Tip:** You could choose to use a percentage. Instead of **128M**, you could use **50%** to state that you will allocate 50% of total available RAM to Rapid Cache. This way if you start running out of RAM, you can simply ask your host to bump you up, and no further configuration changes are needed._

####  Mount the RAM-based partition.

This reads the details you just supplied and mounts the partition accordingly.

```bash
$ mount -a
```

#### Check statistics; i.e., a quick review of what you just accomplished.

```bash
$ df -h "$rapidcache_cache_dir" # Show stats for this new tmpfs.
```

![Cache directory statistics after creation](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-4.png)

---

### Step 5: Re-enable Rapid Cache

Your cache directory is now backed by RAM :-)

![done](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-5.png)

---

## How do I know it's working?

Once you've re-enabled Rapid Cache, give it a few minutes (or a few hours, depending on how much traffic you receive), and then check statistics again. You should see that your new RAM-based partition is beginning to fill-up with cache files; i.e., cached pages stored by Rapid Cache.

```bash
$ df -h "$rapidcache_cache_dir"; # Show stats for this new tmpfs.
```

![Working RAM cache directory](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/tutorials/3-6.png)

_**Note:** If you're checking stats after a previous session ended, the temporary `$rapidcache_cache_dir` variable may no longer exist. That's fine. However, to check stats you will need to run the command with the full path instead of the variable._

```bash
df -h /var/www/website/wp-content/cache/rapid-cache/cache
# Change the directory path to your own Rapid Cache cache directory.
```