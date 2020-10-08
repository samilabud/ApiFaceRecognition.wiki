Welcome to the ApiFaceRecognition wiki!


**To run on development you can use:**

PORT=3001 npm start

**To config use:**
constants/config.js

**Script to create tables on Postgres:**

CREATE DATABASE facerecognitiondb
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'Spanish_Dominican Republic.1252'
    LC_CTYPE = 'Spanish_Dominican Republic.1252'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;

CREATE SEQUENCE public.login_id_seq
    INCREMENT 1
    START 1
    MINVALUE 1
    MAXVALUE 2147483647
    CACHE 1;

CREATE SEQUENCE public.users_id_seq
    INCREMENT 1
    START 1
    MINVALUE 1
    MAXVALUE 2147483647
    CACHE 1;

CREATE TABLE public.login
(
    id integer NOT NULL DEFAULT nextval('login_id_seq'::regclass),
    hash character varying(100) COLLATE pg_catalog."default" NOT NULL,
    email text COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "emailUniqueLogin" PRIMARY KEY (id)
        INCLUDE(email)
)

CREATE TABLE public.users
(
    id integer NOT NULL DEFAULT nextval('users_id_seq'::regclass),
    name name COLLATE pg_catalog."default",
    email text COLLATE pg_catalog."default" NOT NULL,
    entries bigint DEFAULT 0,
    joined timestamp without time zone NOT NULL,
    CONSTRAINT users_pkey PRIMARY KEY (id),
    CONSTRAINT "emailUnique" UNIQUE (email)
)


