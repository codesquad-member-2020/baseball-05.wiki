![image](https://i.imgur.com/5ZJXnh9.png)

# schema.sql
```
-- -----------------------------------------------------
-- Table `baseball`.`team`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`team`
(
    name VARCHAR(45) PRIMARY KEY
);

-- -----------------------------------------------------
-- Table `baseball`.`player`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`player`
(
    number          INT PRIMARY KEY,
    team_name       VARCHAR(45) REFERENCES team (name),
    name            VARCHAR(45),
    batting_average DOUBLE,
    is_pitcher      BOOLEAN
);

-- -----------------------------------------------------
-- Table `baseball`.`record`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`record`
(
    id              INT PRIMARY KEY,
    player_name     VARCHAR(32) REFERENCES player (number),
    mount           INT,
    hit             INT,
    strike          INT,
    ball            INT,
    `out`           INT,
    batting_average DOUBLE
);


-- -----------------------------------------------------
-- Table `baseball`.`game`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`game`
(
    id        INT PRIMARY KEY,
    user_team VARCHAR(45),
    home_team VARCHAR(45) REFERENCES team (name),
    away_team VARCHAR(45) REFERENCES team (name)
);


-- -----------------------------------------------------
-- Table `baseball`.`inning`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`inning`
(
    id             INT PRIMARY KEY,
    game_id        INT REFERENCES game (id),
    first_half_id  INT REFERENCES half (id),
    second_half_id INT REFERENCES half (id),
    half           ENUM ('초', '말') DEFAULT '초'
);

-- -----------------------------------------------------
-- Table `baseball`.`half`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`half`
(
    id              INT PRIMARY KEY,
    last_bat_player INT NULL,
    total_plate     INT DEFAULT 0,
    `out`           INT DEFAULT 0
);

-- -----------------------------------------------------
-- Table `baseball`.`plate`
-- 타자 별 기록 (타자 교체 시기)
-- 현재 타자 정보를 안가지고 있어도 되나? round에서 가지고 있어서?
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`plate`
(
    id             INT PRIMARY KEY,
    half_id        INT REFERENCES half (id),
    strike         INT DEFAULT 0,
    ball           INT DEFAULT 0,
    first_baseman  VARCHAR(45) NULL,
    second_baseman VARCHAR(45) NULL,
    third_baseman  VARCHAR(45) NULL
);

-- -----------------------------------------------------
-- Table `baseball`.`round`
-- 선수의 투구별 기록
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`round`
(
    id int PRIMARY KEY,
    plate_id int REFERENCES plate (id),
#     point int,
    strike int DEFAULT 0,
    ball int DEFAULT 0,
    `out` int DEFAULT 0,
    hit int DEFAULT 0
);

-- -----------------------------------------------------
-- Table `baseball`.`MATCH_TABLE`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `baseball`.`MATCH_TABLE`
(
    id          INT PRIMARY KEY,
    home_team   VARCHAR(45) NULL,
    away_team   VARCHAR(45) NULL,
    is_selected BOOLEAN DEFAULT FALSE
);

```