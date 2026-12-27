---
title: How Many Matches Until a Goal Scorer's Metrics Mean Something?
author: 'Emaly Vatne'
date: '2026-12-27'
slug: stabilization
categories: []
subtitle: ''
summary: 'Stabilization points and shrinkage for goals and chances in the NWSL, WSL, Frauen Bundesliga and Liga F.'
authors: []
lastmod: '2026-12-27T20:57:45-05:00'
projects: []
---

### Introduction

A few months ago, I wrote about Stein's Paradox. Essentially, this is an
analytical approach for when  you're estimating three or more averages at once (e.g., the true ability of a group of players), you'll be more accurate overall if you pull, or "shrink", each one toward the group average instead of taking it at face value. In the  example from Efron and Morris (1977), Roberto Clemente was batting .400 after his first 45 at-bats of the 1970 season, but shrinkage put his true ability closer to .294. Across all 18 players in their example, the shrunken estimates were about 3.5 times more accurate than the raw averages. I tried this approach as well as a Bayesian analysis with corner kicks in the NWSL, and both shrinkage estiamtes had lower error (RMSE) than the simple average in that analysis as well.

I always thought that would be the first post in some sort of series, but, as with all of my blog posts, I like to wait until I come across a question or hypothesis that prompts/inspires me to do the work and I hadn't quite found it. But recently I came across a nice substack article about stabilization points and applying shrinkage for NBA statistics, and I thought it would be really fun to apply this approach to women's soccer data and extend the Stein's Paradox post!!

One of the specific inspirations of this follow-up analysis is that our forward started the 2026 season with 3 goals in 3 games and 4 goals in 6 games. Naturally, there was immense excitement about having such a prolific striker. Or that was at least the resounding and predominant sentiment. I warned, however, that regression to the mean is an inevitable phenomenon in sport and that true performance is the stochastic combination of what we've observed +/- error (which we bake in in the form of a prior in Bayesian analyses). In this heuristic, the error is noise and often a reflection of (good or bad) luck. (s/o Dr. Pat Ward - if you're a member of the Sport Science Network, I highly recommend listening to his presentation at the 2026 SSN Symposium). With that in mind, it's highly unlikely that 1 goal/game average is reflective of her true performance level since that would not only have her breaking the goal scoring record in the NWSL but basically smashing it. As the NBA article nicely says, "Early in a season luck holds much of the upper hand, over time [true] skill will take over."

This poses the question, "if initial/few observations of performance are inherently noisy, after how many games does observed goal scoring performance reflect true ability?" In other words, when does it stabilize to reflect athletic ability instead of the noise of the metric (if at all??)

Therefore, the purpose of this post is to measure how many games (e.g., metrics standardized per 90 minutes) it takes for basic finishing statistics to reveal a player's true skill, and testing the best ways to project what happens next before a sample catches up. I will apply this across the NWSL, WSL, Frauen Bundesliga, and Liga F. I will make the code as reproducible as possible, but unfortunately the data for this analysis isn't a part of StatsBomb's open data so it can't be entirely open-source. However, if you're interested in discussing this project in more detail, please feel free to reach out (use my personal email: emalyvat@gmail.com).

This report specifically focuses on 3 basic goal-scoring box statistics (all per 90 minutes):

- **Goals**
- **Goal-scoring positions**: how often the player gets a chance of any quality.
- **Big chances**: how often the player gets into a chance with an xG > 0.3 (arbitrary threshold for a 'big chance').

Let's go!!

### Data and Methods

#### Getting Data and Set-Up

First, we need to load the StatsBombR package and we'll also load some additional packages for data wrangling, analysis, and visualization. I will also set my credentials for the StatsBomb data so I can get the data and then set some additional parameters for the rest of the file. 

Although I'm not the biggest fan of AI, one thing I've learned from it is how to better set ggplot themes and color palettes and subsequently apply them in an .Rmd file. I'll set that here as well. This also includes other aesthetic details such as defining the amount of decimal places that will be presented in tables, which is actually seriously so convenient.

```
# palette and theme set -----
pal <- c(blue = "#6E86DC", orange = "#E6B93F", red = "#C04D38", green = "#20604E",
         gray = "#9A9A9A", dark = "#222222")

theme_set(
  theme_minimal(base_size = 12) +
    theme(plot.title = element_text(face = "bold", size = 13),
          plot.subtitle = element_text(size = 9.5, color = "gray35"),
          plot.title.position = "plot",
          panel.grid.minor = element_blank(),
          panel.grid.major = element_line(color = "gray92"),
          axis.line.x = element_line(color = "gray70"),
          strip.text = element_text(face = "bold", hjust = 0),
          legend.position = "bottom", legend.title = element_blank())
)

ft <- function(d, caption = NULL) {
  out <- flextable(d) %>% theme_booktabs() %>% bold(part = "header") %>% bold(j = 1) %>%
    bg(i = seq(1, nrow(d), by = 2), bg = "#F5F5F5") %>% fontsize(size = 10, part = "all") %>%
    padding(padding = 5, part = "all") %>% autofit()
  if (!is.null(caption)) out <- set_caption(out, caption)
  out
}

f1  <- function(x) formatC(x, format = "f", digits = 1)
f2  <- function(x) formatC(x, format = "f", digits = 2)
pct <- function(x, d = 0) paste0(formatC(100 * x, format = "f", digits = d), "%")
sgn <- function(x) sprintf("%+.1f%%", x)
rng <- function(lo, hi, f = f1) paste(f(lo), "to", f(hi))

plain <- function(x) tolower(stringi::stri_trans_general(x, "Latin-ASCII"))

# defining the aesthetics of the actual dependent variables -----
metrics   <- c(goals = "Goals", big = "Big chances", gsp = "Goal-scoring positions")
metric_col <- setNames(unname(pal[c("red", "orange", "blue")]), metrics)
as_metric <- function(x) factor(unname(metrics[x]), levels = unname(metrics))
```

The next chunk of code, which is also hidden, retrieves the data.

After retrieval and some basic wrangling, here is a description of the sample including the competitions, seasons, and relevant pulled details used for the analysis:

```
# summarize the sample grouped by league and season (year) -----
### I've already filtered for only complete matches
pm_all %>%
  group_by(League = league, Season = season) %>%
  
  summarise(
    # count of games and players
    Matches = n_distinct(match_id), `Outfield players` = n_distinct(player_id),
    Attackers = n_distinct(player_id[attacker]), 
    
    # sum of basic goal scorer metrics for each league and season combination
    Goals = sum(goals), 
    `Big chances` = sum(big),
    `Goal-scoring positions` = sum(gsp),
    .groups = "drop") %>%
  mutate(League = as.character(League)) %>%
  
  # make it a flextable
  ft()
```

![SampleTable](sample.png)

#### Definitions

This is in the introduction as well, but again, the 3 goal-scoring box statistics (all per 90 minutes) used in this analysis were:

- **Goals**
- **Goal-scoring positions**: how often the player gets a chance of any quality.
- **Big chances**: how often the player gets into a chance with an xG > 0.3 (arbitrary threshold for a 'big chance').

These were selected because they're generally easy to explain and access and really no other reason. I'm sure this could be applied to many other, more complex metrics of footballing performance. But this is just my blog so I'm going to do what I want. **Importantly, I chose to exclude penalties in this analysis.**

Moreover, minutes played include stoppage time. For this analysis, "attackers" are considered to be strikers, wingers and attacking midfielders, defined by the position where a player spent most of their playing time (reported by StatsBomb).

#### Stabilization point

As in the NBA paper that inspired this work, we take each player's first *n* 90s and the player's next *n* 90s, and correlate the two across players. That is the reliability *r(n)*.

Within this, an *r(n)* near 1 reflects the statistic is all skill (perfect stability) and near 0 if it is all luck (unstable). Then, we fit *r(n) = n / (n + k)* and report *k*, which is **the number of 90s (games) at which half the differences between players are skill**. Ranges are 95% bootstrap ranges over players.

## Shrinkage

The adjusted number is *(x·n + μ·k) / (n + k)*, where *x* is the observed rate, *n* the 90s (games) played and *μ* the prior mean. At *n = k* the player's record and the prior count equally.

```
# build the function to fit the 'k' value -----
### k is the number of 90s (games) at which half the differences between players are skill
fit_k <- function(n, r, w) {
  ok <- is.finite(r) & w >= min_players
  if (sum(ok) < 2) return(NA_real_)
  exp(optimize(\(lk) sum(w[ok] * (r[ok] - n[ok] / (n[ok] + exp(lk)))^2), log(c(0.05, k_grid_max)))$minimum)
}

# build the function to calculate the reliability at each block size -----
### blocks is defined the code chunk abouve which is hidden
stabilize <- function(bs, m, B = n_boot) {
  n  <- as.numeric(names(bs))
  ab <- map(bs, \(b) if (nrow(b)) tibble(id = as.character(b$player_id), a = b[[paste0(m, "_a")]] / b$n90_a,
                                         b = b[[paste0(m, "_b")]] / b$n90_b)
                 else tibble(id = character(), a = numeric(), b = numeric()))
  ids  <- unique(unlist(map(ab, "id")))
  idx  <- map(ab, \(x) match(ids, x$id))
  calc <- function(rows) {
    r <- map2_dbl(ab, idx, \(x, i) { j <- i[rows]; j <- j[!is.na(j)]
      if (length(j) < min_players) NA_real_ else suppressWarnings(cor(x$a[j], x$b[j])) })
    list(r = r, k = fit_k(n, r, map_int(ab, nrow)))
  }
  est  <- calc(seq_along(ids))
  boot <- if (B > 0) replicate(B, calc(sample.int(length(ids), replace = TRUE))$k) else NA_real_
  list(k = est$k, lo = unname(quantile(boot, .025, na.rm = TRUE)), hi = unname(quantile(boot, .975, na.rm = TRUE)),
       boot = boot, curve = tibble(n = n, r = est$r, players = map_int(ab, nrow)))
}

rate   <- function(d, m) sum(d[[m]]) / sum(d$n90)
shrink <- function(count, n, mu, k) (count + mu * k) / (n + k)
cut_vs <- function(err, base) 100 * (1 - mean(err^2) / mean(base^2))  

# bootstrap over players -----
boot_cut <- function(id, err, base, B = n_boot) {  
  s <- rowsum(cbind(err^2, base^2), as.character(id))
  b <- replicate(B, { j <- sample.int(nrow(s), replace = TRUE); 100 * (1 - sum(s[j, 1]) / sum(s[j, 2])) })
  tibble(cut = cut_vs(err, base), lo = unname(quantile(b, .025, na.rm = TRUE)),
         hi = unname(quantile(b, .975, na.rm = TRUE)), n = length(err), players = nrow(s))
}
```

### Results

#### How many 90s (games) each statistic takes to stabilize

```
# apply the functions -----
### build the blocks
bs_att <- block_set(att)
bs_all <- block_set(pm)

### stabilization and k
stab_att <- map(set_names(names(metrics)), \(m) stabilize(bs_att, m))
stab_all <- map(set_names(names(metrics)), \(m) stabilize(bs_all, m))
k_att    <- map_dbl(stab_att, "k")

stab_tab <- bind_rows(
  imap_dfr(stab_att, \(s, m) tibble(m, pop = "Attackers", k = s$k, lo = s$lo, hi = s$hi)),
  imap_dfr(stab_all, \(s, m) tibble(m, pop = "All outfield players", k = s$k, lo = s$lo, hi = s$hi))) %>%
  mutate(stat = as_metric(m), fast = k < min(block_sizes))

# present as a flextable -----
stab_tab %>%
  arrange(desc(pop), k) %>%
  transmute(Players = pop, Statistic = as.character(stat),
            `Means something after` = paste0(f1(k), " 90s"),
            `95% range` = rng(lo, hi)) %>%
  ft("Table 1. How long each statistic takes to stabilize: the 90s at which half the differences between players are skill.") 

# graph k -----
stab_tab %>%  
  dplyr::filter(pop == "Attackers") %>% 
  ggplot(aes(k, reorder(stat, k), color = pop, group = pop)) +
  geom_linerange(aes(xmin = lo, xmax = hi), linewidth = 2, alpha = .4, position = position_dodge(width = .55)) +
  geom_point(aes(shape = fast), size = 3, position = position_dodge(width = .55), stroke = 1.1) +
  geom_text(aes(label = f1(k)), position = position_dodge(width = .55), vjust = -1, size = 3.2, fontface = "bold",
            show.legend = FALSE) +
  scale_x_log10() +
  xlim(0,15) +
  scale_shape_manual(values = c(`FALSE` = 16, `TRUE` = 1), guide = "none") +
  labs(title = "How many 90s (games) each statistic takes to stabilize in attackers",
       subtitle = "Point = estimate \nBar = 95% range",
       x = "90s (games) played until a statistic is half skill, half luck (log scale)", y = NULL) +
  theme(legend.position = "none")
```
![kTable](kTable.png)

![kGraph](kGraph.png)

This is already incredibly interesting. Our analysis suggests that the observed goals scored per 90 and getting into "big chances" per 90 does not stabilize until after 10 games have been observed!!!!!!! That's actually incredible (and validating lol). Tying it back to the example that inspired this analysis, anyone who was excited by 3 goals in 3 games (or 4 in 6) was fooled by noise; the signal may not have been elucidated for \~4 more games).

Interestingly, I recently read a tweet from an analyst that said, "...good luck finding an ‘xG overperformance’ that actually holds from season to season. *the most stable & reliable finishing metric i’ve found is [at a simple level] a player’s ability to get into high value scoring positions. everything else is noise.* (<https://x.com/jamestalksall/status/2133134782049776045?LW=EFpVeL0A5jzyz2p25-M&s=20>). This is partly demonstrated here: the most stable metric in this analysis is indeed a player's ability to get into goal-scoring positions. I think the instability of "big chance positions" is interesting so I'd be curious what the analyst meant by, "get into high value scoring positions." Nonetheless, this is already very interesting and practically really useful. Goals scored per game might reflect true ability after at least 10 games (although this is probably specific to the league in which is observed... which will probably be the next blog post... and maybe even in that given season since leagues are evolving rapidly in the women's game).

#### Applying shrinkage

Ideally, identifying stabilization points helps improve predictions. Here, *k* and the attackers' average come only from seasons starting before the start of the 2024 European calendar season (July 2024). They are then used to predict later seasons; in other words, we take a player's first *n* 90s (games), shrink them toward the average, and then predict the athlete's next *n*.

![ShrinkagePredError](ShrinkagePredError.png)

What this is showing is, if we observed the number of games on the x-axis (e.g., 3 90s), and applied the shrinkage value, that's the amount of error we would cut from the predicted value in an effort to "reduce the noise" from the assumed equation that observed performance = some combination of true skill + error (e.g., luck). Although it's slightly counter-intuitive, the graph is built so that a positive value means the shrinkage *reduced* the error in the predicted value.

The error cut from the predicted value after observing 5 90s (games) 28.9% for goals, 31% for big chances, and 13.2% for goal-scoring positions. After 10 90s (games), it decreases to 20.3%, 26.0%, and 8.6%, for goals, big chances, and goal-scoring positions, respectively. This decreased in the amount of error cut from the predicted value as more games have been observed makes sense considering that in the previous section we demonstrated that the goals scored per 90 and big chances metrics become "stable" or at least \~half luck and half skill after 10 games observed but are highly noisy until then.

#### Tapering expectations for "hot runs"

3 goals from 3 games (and 4 goals in 6 games) is naturally easy to getexcited about. When a young female sport scientist warns against inflated expectations and says, "true performance = what we've observed +/- error", she is largely ignored and dismissed. Her take is mistaken for pessimism while she perceives theirs as naivety. Perhaps if I had written this months ago that it would be received differently. But we're here now and this article hopefully demonstrates important objectivity behind why "hot starts" should not be inherently taken to mean this player is the next best thing.

For the next step of this analysis, I want to look at different players who "started off hot/strong" in their seasons in terms of goals per game, what they regressed to (if at all, although this is the most likely), and what should have been expected of them despite what was observed.

In this code, I split every attacker's season into two parts: their first 4 appearances and then all observations after that. For each part, I summed their goals, big chances, goal-scoring positions, and 90s played. I only kept players who played at least 2 full games' worth of minutes in those first 4 appearances and at least 5 more afterward, so there was enough on both sides to make a fair comparison. Then, I defined a "hot" start as scoring at least 3 goals in those first 4 appearances. Finally, I calculated the average rate per 90 across all attackers, which is the value the shrinkage estimates get pulled toward.

```
### just specify the last name of Spanish players
name_fix <- c("Salma Paralluelo Ayingono" = "Paralluelo",
              "Claudia Pina Medina"       = "Pina",
              "Ana Franco de la Vega"     = "Franco")
last_name <- function(x) coalesce(unname(name_fix[x]), word(x, -1))

ex <- hot %>% arrange(desc(goals_a), n90_a) %>% head(8) %>%
  transmute(label = paste(last_name(player), str_remove(as.character(league), "Frauen "), season, sep = "\n"),
            start = goals_a / n90_a, est = shrink(goals_a, n90_a, mu_att["goals"], k_att["goals"]),
            rest = goals_b / n90_b) %>%
  mutate(label = factor(label, unique(label)))

ggplot(ex, aes(x = label)) +
  geom_hline(yintercept = mu_att["goals"], linetype = 2, color = "gray40") +
  geom_point(aes(y = start, color = "First matches"), shape = 1, size = 3, stroke = 1.2) +
  geom_point(aes(y = est, color = "Shrinkage Estimate"), size = 3) +
  geom_point(aes(y = rest, color = "Rest of the season"), size = 3) +
  scale_color_manual(values = c("First matches" = pal[["red"]], "Shrinkage Estimate" = pal[["gray"]],
                                "Rest of the season" = pal[["blue"]]),
                     breaks = c("First matches", "Shrinkage Estimate", "Rest of the season")) +
  scale_y_continuous(expand = expansion(mult = c(.05, .08))) +
  theme(axis.text.x = element_text(size = 9, lineheight = 1.1)) +
  labs(title = "Hot starts vs. what is a more appropriate expectation",
       subtitle = sprintf("Most goals through first %d games for attackers\nDashed line = all attackers' average goals per 90 (%s)",
                          S, f2(mu_att["goals"])),
       x = NULL, y = "Goals per 90")
```

![HotStarts](HotStarts.png)

In this graph, I filtered for the "hottest" starts among attackers in the sample, defined by the highest goals per game through the first 4 games of a season. This observation is shown using the empty red circle. I also plotted the observed goals per game value for that player through the rest of the season, shown using the blue dot. The different between these values again demonstrates the heuristic, "true performance = what we've observed +/- error" and that initial observations are inherently quite noisy and with more games, it generally settles close to the mean. 

For some of these players, our shrinkage estimate understimates their goals per game vs. what was observed for them through the rest of the season. This appears to be true for Salma Paralluelo, Claudia Pina, Sam Kerr, Bunny Shaw, and Ewa Pajor. This is obviously a (non-exhaustive; in other words, some elite strikers didn't have a "hot start" to be included in this analysis) list of the top strikers in women's football. There are certainly other analytical approaches that can more deliberately weight the shrinkage (e.g., prior) for particular players. For example, for the players I named above, I would want to give less weight to the attackers' average, since these players are certainly above average. While their goals per game is probably an overestimate of their ability, the attackers' average is definitely below their level, and their true performance most likely falls somewhere in between and not that close to the average value.

Selina Cerci is an interesting player in this sample. She just got a big move to Arsenal in the summer of 2026 from Hoffenheim, where she scored 32 goals in 43 appearances between 2024–2026 (that might be wrong; I pulled that from Wikipedia). In this analysis, she got included in this "hot" start graph for her 5 goals in the first 3 games (presented as 5 goals in 4 games on my graph) of the 2025/2026 Frauen Bundesliga season. After that, however, her goals per game average was nearly the exact same as the shrinkage estimate - actually slightly below it. Overall in the 2025/2026 Frauen Bundesliga season, she scored 16 goals in 23 appearances, a strong 0.69 goals per game average, but excluding the 5 goals in the first 3 games, it regresses to 0.55, as shwon on the graph. 

![HotRuns](HotRuns.png)

Here is another illustrative example of "hot" runs, except this time the hot streak could come at any point in the season instead of the first few games of the season. This is showing the 12 highest-scoring runs in the sample where an attacker scored at least 5 non-penalty goals across at least 4 straight appearances. "During the run" is their goals per 90 in those 4 games, "Shrinkage Estimate" is what we would have predicted from then on by pulling that rate toward the average attacker (0.25ish goals per 90), and "Rest of the season" is what actually happened next.

This is another example demonstrating just how noisy goals per game is. It's inherently an unreliable metric to evaluate players and certainly too unreliable to recruit off of. There may be players who over perform the shrinkage estimate, but like the tweet said earlier that I referenced: it's unlikely to find a player who *sustains* that overperformance. 

#### Match-by-match for selected attackers

Bringing this project back to what initially inspired it, I wanted to visualize these 3 goal scoring statistics as they were observed across a season (and as they regressed to the mean) vs the shrinkage estimate. I'll also present this for other players I'm curious about.

First up is Melissa Kossler in the 2026 NWSL season for Denver Summit:  

![Kossler](Kossler.png)

And here is the same plot but for Selina Cerci in the 2025/2026 Frauen Bundesliga season, since I just discussed her example a second ago:   

![Cerci](Cerci.png)

And lastly, out of curiosity, here is Bunny Shaw and Sam Kerr in the 2025/2026 season.

![ShawKerr](ShawKerr.png)

This last one might be my favorite graph and prompts my last analysis that I will present. It makes me wonder, if getting into goal-scoring positions is so stable, who is good at it? And does it demonstrate ecological validity in that it identifies the "best" strikers in the women's game? I think this would have huge implications for striker recruitment if it does!!

#### Who is good at what is stable?

To reiterate, this last analysis looks at which players have the top 10 highest goal-scoring positions per 90 in the women's game across all seasons/observations. I chose to plot/rank the players by the observed goal-scoring positions per 90 and added a point for the shrinkage estimate. I also chose to filter for only players that have at least 10 90-minute games. The vertical dashed line represents the average across all attackers in the sample.

```
min_90s <- 10
# fix Miedema's name: 
show_name <- c("Anna Margaretha Marina Astrid" = "Vivianne Miedema")

top_gsp <- pm_all %>%
  filter(attacker) %>%
  group_by(player_id, player) %>%
  summarise(league = as.character(last(league, order_by = match_date)),
            gsp = sum(gsp), n90 = sum(n90), .groups = "drop") %>%
  filter(n90 >= min_90s) %>%
  mutate(observed = gsp / n90,
         est = shrink(gsp, n90, mu_att[["gsp"]], k_att[["gsp"]]),
         player = coalesce(unname(show_name[str_squish(player)]), player)) %>%
  slice_max(observed, n = 10, with_ties = FALSE)

avg_line <- tibble(x = mu_att[["gsp"]],
                   lab = sprintf("All Attackers' Average (%s)", f2(mu_att[["gsp"]])))

ggplot(top_gsp, aes(y = reorder(player, observed))) +
  geom_col(aes(x = observed, fill = "Actual Observed Rate"), width = .65) +
  geom_vline(data = avg_line, aes(xintercept = x, linetype = lab), color = pal[["dark"]], linewidth = .7) +
  geom_point(aes(x = est, color = "Shrinkage Estimate"), size = 3.5) +
  geom_text(aes(x = pmax(observed, est), label = sprintf("%s (%s)", f2(observed), f2(est))),
            hjust = -.2, size = 3.4, fontface = "bold", color = pal[["dark"]]) +
  # player name, with the league in smaller text underneath
  geom_text(aes(x = 0, label = paste0(player, "  ")), hjust = 1, nudge_y = .14, size = 3.9, color = "gray20") +
  geom_text(aes(x = 0, label = paste0(league, "  ")), hjust = 1, nudge_y = -.2, size = 2.8, color = "gray50") +
  coord_cartesian(clip = "off") +
  scale_fill_manual(values = c("Actual Observed Rate" = pal[["blue"]])) +
  scale_color_manual(values = c("Shrinkage Estimate" = pal[["orange"]])) +
  scale_linetype_manual(values = "dashed") +
  scale_x_continuous(expand = expansion(mult = c(0, .2))) +
  theme(panel.grid.major.y = element_blank(),
        axis.text.y = element_text(size = 12, color = "transparent")) + 
  labs(title = "Top 10 attackers by goal-scoring positions per 90",
       x = "Goal-scoring positions per 90", y = NULL)
```

![GSP](GSP.png)

This plot is really telling. Some of the best attacker in the world are on this list, which isn't that surprising considering my last reflection. These are some of the best attackers and they are at the top of the rankings in what seems to be the most stable of the 3 analyzed attacker statistics.

### Discussion and Conclusions

The purpose of this analysis was to measure how many games it takes for basic goal-scoring statistics to reflect a player's true ability, and to test whether shrinkage gives us a better idea of what comes next. This was specifically a follow-up on/extension of my old post on Stein's Paradox as well :) This analysis found that, among attackers in the NWSL, WSL, Frauen Bundesliga, and Liga F, goals and big chances per 90 took about 10 games to relfect half skill and half luck (*r(n)* = 0.5), while getting into goal-scoring positions per 90 took only about 4. Shrinking early observations toward the average of all attackers in the sample also improved predictions, especially in small samples: after 5 games, it cut the prediction error for goals by 28.9%. In other words, a hot start in terms of goals scored per 90 tells us much less than we want it to and might reflect more "luck" (aka error/noise), but how often a player gets into position to score tells us something useful about true skill fairly quickly.

It's important to note that this analysis describes performance in the league in which it was observed and summarizes it across attackers in all four leagues, but it stops short of addressing how that performance would translate from one league to another. Selina Cerci, who was highlighted in the results section, might turn out to be a great example of this. We can estimate her goal-scoring ability from what she did in the Frauen Bundesliga, but this analysis is not constructed in a way that models what to expect from her at Arsenal in the WSL. Other modeling approaches offer a path toward that question. For example, Tureen and Chen used hierarchical models on five seasons of English Premier League data to estimate each player's impact on the probability of scoring, after accounting for shot characteristics like distance, angle, and defensive pressure. They also modeled how that impact changed from season to season. Their work stayed within one league, and they caution that player impacts are only comparable within the sample used to build the model. However, the same framework could be extended by adding league as another level and using players who have moved between leagues to estimate how performance carries over. That would be incredibly useful for recruitment when considering players from other (often less competitive) leagues.

The choice of prior or how the shrinkage estimate is calculated also matters. I shrunk most of these estimates toward the average of all attackers because this is, indeed, just a chill blog post lol. But that average is a pretty reductive starting point for someone like Bunny Shaw or Ewa Pajor, and it's likely why their shrinkage estimates were too low after their observed performance. A better prior might be the player's own scoring history, the average for her position or league, or a weighted combination that leans more on her own record as it grows. Or even a subjective expection reflected as a prior in a Bayesian model. I think this might just be the 3rd post in this little series!!! Don't get too excited everyone!! :D

Now… you might be reading this and thinking, "isn't goal-scoring positions just shots per game?" And yeah, they basically are (non-penalty) shots... Uh... yeah. So yeah. **Shooters shoot dawg!!** Not really sure honestly if this undermines all of this work so I'm just going to leave that up to you, the rare reader who has gotten all the way to this point in my post.

Overall, my biggest takeaway is that, in player recruitment/talent identification, it's risky to put a lot of value on a player with a high goals per game average who ranks low in getting herself into goal-scoring positions, especially in a small sample. That profile suggests to me that she may be overperforming and that often is not sustainable (as that tweet that I referenced said). The best strikers, such as Bunny Shaw and Ewa Pajor, do both: they get into goal-scoring positions often AND they finish. So when trying to find a "diamond in the rough", how often a player gets into goal-scoring positions may be a better early indication of potential than goals per game. 

I know figures aren't usually put in the discussion... but this is my blog so I don't have to follow any made-up rules. One way that the point above about how finding players who consistently get into high amounts of goal-scoring positions often AND finish could be easily visualized using a quad chart. I generally use the median for building a quad chart, but I chose to use mu (the average of all attackers) since this is such a large sample.

![Quad](Quad.png)

As I conclude this, I think I need to extend how I feel this adds to recruitment by clarifying that this is indeed no replacement for video analysis. Really, these two approaches work in tandem but there are so many things that matter, especially, in football, that cannot be measured but good scouts/eyes for talent can see.

With all of that being said, the next time your striker is off to a hot start or is in a good run of form, enjoy it!! Just maybe give it 10 games before expecting to rewrite the record books lol.

## References

Efron, B., & Morris, C. (1977). Stein's paradox in statistics. Scientific American, 236(5), 119–127.

Tureen, T., & Chen, I. Estimating Player Impact over Time: Player-Adjusted Hierarchical Models for Scouting & Performance Evaluation in English Football (Soccer). Presented at the 2025 Hudl Performance Insights Conference.