# riscv-CMOs wiki

This is the wiki for the RISC-V CMOs (Cache Management Operations) Technical Group.

[[RISC-V standard disclaimer]]

## Upcoming

See [RISC-C Tech Groups Calendar](https://sites.google.com/a/riscv.org/risc-v-staff/home/tech-groups-cal), for info including Zoom links

### [[Agenda for CMOs TG]]

Overall agenda, across multiple meetings and emails.

### First CMO TG meeting: Wed Sept 23, 2020, 5pm (US west coast time). 
* First Meeting - this will NOT be the regular time.
* Organization / administrivia stuff
* If time permits, start in-person technical discussions (as opposed to thiose already running on mailing list)
   * TBD: agenda
   * Probably *NOT* the [Issue #9: FIRST BIG QUESTION: Address Range vs per-Cache-Line CMO instructions]( https://github.com/riscv/riscv-CMOs/issues/9), which is contentious
   * I hope that we can get some smaller technical issues out of the way first.
      * some of which are in the issues database: https://github.com/riscv/riscv-CMOs/issues
      * Use cases - e.g. noncoherent I/O and MP; security; power management; persistence
      * Example system cobnfiguratuions - #ccahe levels, etc
          * not an exhaustivbe list
          * but a list of configuratuions we should definitely try to support

### Start of regular recurring meetings: Monday Sept 28, 2020, 9am (US west coast time) - and every 2nd Mondaty t
* Continuing ...


## [[RISC-V CMO proposal]]

See [separate page](RISC-V CMO proposal) for links to the generated PDF and HTML for "releases",
as well as info on how to access.  

Note that as of Sept 2020, the proposal is actually generated from pages in this wiki.

## [[Administrivia]]

### CMO TG 

Chair: Andy Glew (SiFive)

Vice-chair: David Kruckemyer (Ventana)

GitHub riscv/riscv-CMOs [repo](https://github.com/riscv/riscv-CMOs) and [wiki](https://github.com/riscv/riscv-CMOs/wiki)
* note: repo has wiki as a git submodule. C;one'ing using SSH works; cloning via HTTPS has problems, e.g. GitHub desktop client
* As of Sept 2020, the GitHub repo - especially the wiki - is the true "home" of most of the CMO TG

Traditional RISC-V TG "homepage": https://lists.riscv.org/g/tech-cmo
* NOTE: inconsistent spelling: "CMOs" on GitHub, but "cmo" on lists.riscv.org
* Although the wiki has most "home" info, including proposals andf agendae, lists.riscv.org is the hub for stuff like
    * Mailing list: tech-cmo@lists.riscv.org
       * subscription info
       * email messages archive: https://lists.riscv.org/g/tech-cmo/topics
       * yet another wiki
* files: https://lists.riscv.org/g/tech-smo/files
   * not used as of Sept 2020
   * but may be used in future if we need access restricted to members 

Calendar: 
* CMO TG meetings are posted on https://sites.google.com/a/riscv.org/risc-v-staff/home/tech-groups-cal
  * as are all RISC-V TG meetings - all on the same calendar
* ical:  https://calendar.google.com/calendar/ical/c_sumcgd4h4k09ktuppmqjb27o1s%40group.calendar.google.com/public/basic.ics
* Zoom links will be posted in the calendar item
  * or possibly in a file in https://lists.riscv.org/g/tech-smo/files, linked to friom the calendar item
  * but will NOT be sebt in email.

Wikis: there are two (2) wikis available to the CMOs TG:
1. GitHub wiki https://github.com/riscv/riscv-CMOs/wiki - the "main" wiki as of Sept 2020
   * contains a draft CMO proposal
   * clone as a submodule of the GitHub (code) repo https://github.com/riscv/riscv-CMOs
2. https://lists.riscv.org/g/tech-cmo/wiki
   * not used as of Sept 22, 2020
   * big advantage over the GitHub wiki: allows copy-paste of bitmap images, e.g. diagrams - easier than up0loading image files

Issue Tracking: on the GitHub wiki https://github.com/riscv/riscv-CMOs/issues

Network locations - GitHub repo, wiki, mailing lists, etc.

See [[TOC - Table of Contents]]
  * almost certainly out of date
  * TBD: [[automate generation and update of wiki TOC]] as wiki evolves

## Wiki Administrivia
* [[hack-relative-URLs-in-github-project-wiki-repo]]
* [[Sharing Drawings and Diagrams]]


# [[Non-CMO stuff to be deleted]]
